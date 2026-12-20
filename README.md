# vsphere-rke

Deploys an **RKE2** Kubernetes cluster on **Ubuntu LTS VMs on vSphere** (24.04 by default, 26.04 selectable), then the **vSphere CPI and CSI** drivers
and a StorageClass backed by a tag-based **SPBM storage policy**, plus **MetalLB** (L2) and RKE2's **Traefik** ingress
controller on a fixed LoadBalancer IP.

`storage_backend` chooses the cluster storage (stage 4):

| `storage_backend` | Volumes | Snapshots | In vCenter |
|---|---|---|---|
| `vsphere` (default) | vSphere CSI, First Class Disks on the SPBM policy's datastore; out-of-tree CPI | VolumeSnapshotClass `vsphere-csi` (not yet exercised in a lab) | CSI account, role, tag, storage policy |
| `lvm` | **TopoLVM** on an LVM thin pool on a second disk of every node (`data_disk_gb`) | VolumeSnapshotClass `topolvm-thin` (thin snapshots, restore into a new PVC) | nothing beyond the provisioner |
| `local-path` | **local-path-provisioner**, hostPath directories on the node's root disk | none | nothing beyond the provisioner |

`lvm` and `local-path` use RKE2's built-in cloud controller and create no CSI account. RKE2 ships the snapshot
CRDs and controller, so a CSI driver with a snapshot class is all that snapshots need. With an empty
`metallb_address_pool`, `site.yml` skips stage 5 and RKE2's Traefik stays a DaemonSet on host ports 80/443.

Every tool (OpenTofu, Ansible, govc, Helm, kubectl) runs inside one container image built from this repo.
The jump box only needs Docker.

```
 jump box (Docker only)
 └─ toolbox container ──► stage 1  Ansible   vCenter bootstrap        (SSO admin)
                         ├► stage 2  OpenTofu  node VMs                 (provisioner account)
                         ├► stage 3  Ansible   OS prep + RKE2           (SSH key)
                         ├► stage 4  Ansible   storage_backend: CPI + CSI + StorageClass (CSI account, in-cluster)
                         │                     or TopoLVM (lvm) or local-path-provisioner (local-path)
                         └► stage 5  Ansible   MetalLB + Traefik        (kubeconfig)
```

## What gets created

**In vCenter (stage 1, run as the SSO administrator):**
- Two SSO service accounts: `svc-<cluster>-prov`, used by OpenTofu only, and `svc-<cluster>-csi`, used by the
  in-cluster CPI/CSI only. With `storage_backend` `lvm` or `local-path`, only the provisioner account and its two roles exist, and the tag and storage
  policy below aren't created.
- Three least-privilege roles: `<cluster>-provisioner`, `<cluster>-placement` and `<cluster>-csi`, granted only
  on the objects they need. The minimum profiles are in
  [docs/vcenter-user-profiles.md](docs/vcenter-user-profiles.md), and `playbooks/vcenter-access.yml` creates
  and verifies them on their own.
- The VM folder `<cluster>` (`vm_folder`; several clusters can share one, and `99-destroy.yml` deletes it only when empty).
- The tag category `<cluster>-k8s-storage` and tag `<cluster>-csi-datastore`, attached to the CSI datastore.
- The tag-based storage policy `<cluster>-csi-policy`.
- The template `rke2-ubuntu-<codename>-tpl` (e.g. `noble` for 24.04), made from the Ubuntu cloud image OVA, once per release: every cluster
  of that release in the same folder clones it, and the first one to need it builds it. It is never booted, and its vApp
  options are removed.

**Nodes (stage 2):** `control_plane_count` × `<cluster>-cp-NN` and `worker_count` × `<cluster>-wk-NN`, cloned with
`disk.EnableUUID`, hardware version 21 and cloud-init through guestinfo. DHCP is the default; static IPs are optional.
With `storage_backend: lvm` each node gets a second disk of `data_disk_gb` (default 50) holding an LVM volume group
with a thin pool (`data`/`pool0`, role `lvm_data`), for TopoLVM: application volumes off the root disk, with snapshots.

**Cluster (stages 3–5):**
- RKE2 (lablabs.rke2 role) with its packaged Traefik as ingress controller (`rke2_ingress_controller: traefik`;
  Traefik's version follows `rke2_version`); an external cloud provider with `vsphere`, the built-in one otherwise.
- Storage, by `storage_backend`:
  - `vsphere`: the vSphere CPI (Helm chart `vsphere-cpi`) and CSI driver (upstream vanilla manifest), the default
    StorageClass `vsphere-csi` with `storagepolicyname: <cluster>-csi-policy`, and the VolumeSnapshotClass `vsphere-csi`;
  - `lvm`: TopoLVM (Helm chart, namespace `topolvm-system`, no webhook or scheduler extender: storage capacity
    tracking), the default StorageClass `topolvm-thin` (ext4, WaitForFirstConsumer, expandable) and the
    VolumeSnapshotClass `topolvm-thin`;
  - `local-path`: local-path-provisioner and its default StorageClass `local-path`.
- MetalLB (Helm chart, L2 mode, native speaker without FRR) with the pool `<cluster>-pool` from `metallb_address_pool`.
- Traefik reconfigured through a `HelmChartConfig`: a Deployment behind a `LoadBalancer` service on `traefik_lb_ip`
  (instead of RKE2's default DaemonSet with host ports 80/443); `traefik` is the default IngressClass.

## Prerequisites
- A Linux host with Docker (Compose v2+, buildx) that can reach vCenter, the node network and the internet
  (GitHub, Docker Hub, PyPI, Ansible Galaxy, cloud-images.ubuntu.com, get.rke2.io).
- The vCenter SSO administrator password, used only by stage 1 and the bootstrap teardown.

## Quick start
```bash
git clone <this repo> vsphere-rke && cd vsphere-rke     # or copy it to the jump box

# 1. Build the toolbox image (host networking: see "Docker and the lab DNS" below)
docker buildx bake -f compose.yaml --allow=network.host toolbox

# 2. Secrets
mkdir -p .state/home && chmod 700 .state
cp inventory/group_vars/all/vault.yml.example inventory/group_vars/all/vault.yml   # edit the values
docker compose run --rm toolbox ansible-vault encrypt inventory/group_vars/all/vault.yml

# 3. Lab values: copy overrides.yml.example to overrides.yml and set vCenter, datacenter, cluster, datastore,
#    network and the MetalLB pool; review the defaults in main.yml (cluster name, counts, network mode...)
cp inventory/group_vars/all/overrides.yml.example inventory/group_vars/all/overrides.yml

# 4. Deploy everything
docker compose run --rm toolbox ansible-playbook playbooks/site.yml --ask-vault-pass
```

The kubeconfig is written to `.state/kubeconfig`. The toolbox already points `KUBECONFIG` at it:
```bash
docker compose run --rm toolbox kubectl get nodes -o wide
```

For unattended runs, put the vault password in `.state/vault-pass` (mode 600) and add
`-e ANSIBLE_VAULT_PASSWORD_FILE=/work/.state/vault-pass` after `docker compose run --rm`.

## Stages
| Playbook | Does | Useful options |
|---|---|---|
| `playbooks/01-vcenter-bootstrap.yml` | SSO users, roles, folder, storage policy, permissions, template | `--tags users,roles,permissions,storage_policy,template`; `-e force_template=true`; `-e sso_reset_passwords=true` |
| `playbooks/02-nodes.yml` | `tofu apply` for the node VMs, writes `inventory/nodes.generated.yml`; LVM volume group + thin pool on the data disk | `-e tofu_debug=true` (vSphere SOAP trace for privilege errors) |
| `playbooks/03-rke2.yml` | apt upgrade, multipath blacklist, extra CAs, RKE2 (and its `registries.yaml`) | — |
| `playbooks/04-vsphere-csi.yml` | CPI, CSI, StorageClass; or local-path-provisioner | `-e csi_smoke_test=true` / `-e local_path_smoke_test=true` (PVC + pod round trip) |
| `playbooks/05-ingress.yml` | MetalLB, Traefik on a LoadBalancer IP | `--tags metallb,traefik`; `-e ingress_smoke_test=true` (whoami through an Ingress) |
| `playbooks/site.yml` | 01 → 05 (05 only with a `metallb_address_pool`) | — |
| `playbooks/vcenter-access.yml` | only the SSO users, roles, folder and permissions, then reads the effective privileges back | `--tags verify`; `-e sso_reset_passwords=true` |
| `playbooks/99-destroy.yml` | `tofu destroy` of the nodes | `-e destroy_volumes=true`, `-e destroy_bootstrap=true`, `-e destroy_template=true` (the shared template) |

Every stage is idempotent, so re-running it is safe and is the normal way to converge.

## Configuration
All variables live in [inventory/group_vars/all/main.yml](inventory/group_vars/all/main.yml) with generic defaults.
Put your lab's values in `inventory/group_vars/all/overrides.yml` (git-ignored; start from
[overrides.yml.example](inventory/group_vars/all/overrides.yml.example)). It's loaded after `main.yml`, so it wins.
The most important:

| Variable | Default | Notes |
|---|---|---|
| `cluster_name` | `rke2-01` | prefix for every vCenter object and VM name |
| `vcenter_hostname` / `sso_domain` | `vcenter.example.com` / `vsphere.local` | logins are `user@<sso_domain>` |
| `vsphere_datacenter` / `vsphere_cluster` | `Datacenter` / `Cluster` | `vsphere_cluster: ""` for a standalone ESXi host (set `vsphere_host`) |
| `vsphere_host` | `""` | ESXi host the node VMs and template are placed on; empty lets the cluster choose. With DRS this sets the initial placement only |
| `vsphere_resource_pool` | `""` | empty means the cluster root pool |
| `vsphere_datastore` | `datastore1` | node VM disks |
| `csi_datastore` | `= vsphere_datastore` | datastore or datastore cluster targeted by the storage policy |
| `vsphere_network` | `VM Network` | |
| `control_plane_count` / `worker_count` | `3` / `2` | the control-plane count must be odd |
| `control_plane_names` / `worker_names` | `[]` / `[]` | explicit VM/node names, one per node; empty = `<cluster>-cp-NN` / `<cluster>-wk-NN` |
| `cp_*` / `worker_*` | 4 vCPU, 8/16 GB, 50/100 GB | root disk: OS and container images |
| `data_disk_gb` | `50` | `lvm` only: second disk on every node for LVM (`lvm_data_vg` `data`, thin pool `lvm_data_thinpool` `pool0` at `90%VG`); `0` = none. Added in place to existing VMs; the role refuses a disk that holds anything |
| `network_mode` | `dhcp` | `static` uses `static_cidr`, `static_ip_offset`, `static_gateway`, `dns_servers` |
| `ubuntu_version` | `"24.04"` | node OS: a key of `ubuntu_releases` (`"24.04"`, `"26.04"`). Applies to new nodes; existing ones must be rebuilt |
| `rke2_version` | `v1.36.5+rke2r1` | any RKE2 release tag; raising it on a running cluster is a rolling upgrade |
| `rke2_api_vip` | `""` | empty means the first server's IP; set a free IP for keepalived HA |
| `storage_backend` | `vsphere` | `vsphere`, `lvm` or `local-path` (table at the top). `vsphere` vs the others is fixed at install (stage 3 sets the cloud controller); `lvm` needs `data_disk_gb` > 0. `vsphere_csi_enabled` is derived from it: don't set it |
| `topolvm_chart_version` / `topolvm_storageclass` / `topolvm_snapshotclass` | `17.4.0` / `topolvm-thin` / `topolvm-thin` | `lvm` only. `topolvm_storageclass_default: true` makes it the default class (and takes the default off an existing `local-path`); `topolvm_overprovision_ratio` `5.0` |
| `csi_version` / `cpi_chart_version` | `v3.7.4` / `1.36.0` | |
| `local_path_version` / `local_path_node_path` | `v0.0.39` / `/opt/local-path-provisioner` | `local-path` only; volumes live on the node's root disk |
| `local_path_alongside` | `false` | with `lvm`: also install local-path, as a non-default class, for volumes still to be moved to TopoLVM. Back to `false` once they are moved and their old volumes deleted: stage 4 then removes local-path-provisioner and its class (refused while a volume or claim still uses it) |
| `storage_policy_name` / `storageclass_name` | `<cluster>-csi-policy` / `vsphere-csi` | |
| `rke2_ingress_controller` | `traefik` | RKE2's packaged ingress controller (`ingress-nginx` and `none` also work; stage 5 assumes Traefik) |
| `node_extra_ca_certs` | `[]` | names of private CAs the nodes trust: `.state/ca/<name>.crt` (git-ignored), installed into the system store by stage 3 |
| `rke2_custom_registry_configs` | `[]` | the RKE2 role's `registries.yaml` `configs` (TLS CA per registry host): see "Private registry" below |
| `metallb_address_pool` | `[]` | **required for stage 5**: free addresses outside the DHCP scope, e.g. `[192.0.2.240-192.0.2.250]`; empty = `site.yml` skips stage 5 |
| `traefik_lb_ip` | `""` | Traefik's fixed IP from the pool; empty lets MetalLB pick |
| `metallb_chart_version` / `metallb_frrk8s` | `0.16.1` / `false` | frr-k8s is only needed for BGP |

Tool versions are pinned in [docker/Dockerfile](docker/Dockerfile) (build ARGs) and
[docker/requirements.*](docker/). Rebuild the image after changing them.

Static IPs example:
```yaml
network_mode: static
static_cidr: 192.0.2.0/24
static_ip_offset: 20          # nodes get 192.0.2.20, .21, ... (control plane first)
```

Private registry (an in-house CA the image pulls must trust):
```yaml
node_extra_ca_certs: [my-ca]          # .state/ca/my-ca.crt, the CA's public certificate
rke2_custom_registry_configs:
  - endpoint: registry.example.com:5050
    config: {tls: {ca_file: /usr/local/share/ca-certificates/my-ca.crt}}
```
Then `playbooks/03-rke2.yml`. A changed `registries.yaml` restarts the RKE2 service on the node: a few
seconds without an API server; running pods carry on. Pull credentials stay in Kubernetes
(`imagePullSecrets`), not here.

The RKE2 `config.yaml` comes from [templates/rke2-config.yaml.j2](templates/rke2-config.yaml.j2), a copy of the
lablabs.rke2 template (`rke2_config`) that leaves out the `server:` line on a single-node cluster: upstream
adds it on every re-run of stage 3 once RKE2 is running, pointing the only node at itself. Re-check the copy
when the role's version in `docker/requirements.yml` changes.

## Troubleshooting
- **`Unrecognized capability ... namespace = http://www.vmware.com/storage/tag`** when creating the storage policy:
  vCenter's storage policy service (sps) only offers tag categories whose associable types are stored as
  `urn:vim25:Datastore`/`urn:vim25:StoragePod`. Stage 1 writes the category that way through the REST API, and
  re-qualifies an existing one, so re-running `01-vcenter-bootstrap.yml --tags storage_policy` fixes it.
  Categories created with the bare names (govc, `vmware.vmware.tag_categories`, other tools) have this problem.
  Saving such a category once in the vSphere Client also fixes it.
- **`Permission to perform this operation was denied`** in stage 2: first run
  `playbooks/vcenter-access.yml --tags verify`. If every grant is present, re-run stage 2 with
  `-e tofu_debug=true` and find the privilege as described in
  [.claude/skills/vsphere-rke/references/privileges.md](.claude/skills/vsphere-rke/references/privileges.md).
  Then delete `.state/vsphere-debug`.
- **Node names/IPs don't match** (node_prep stops with "node IPs changed"): DHCP moved addresses between VMs.
  Re-run `02-nodes.yml` to refresh the inventory, and use DHCP reservations or `network_mode: static`.
- **CPI: "region category ... does not match any tags"**: zone labels are configured but the hosts/VMs aren't
  tagged. Leave `cpi_region_tag_category`/`cpi_zone_tag_category` empty unless you use topology.
- **SSO passwords expire** (default vCenter policy: 90 days). Rotate the vault values and run
  `01-vcenter-bootstrap.yml --tags users -e sso_reset_passwords=true`, then re-run stage 4 to refresh the
  in-cluster secrets.
- **`virtual disks cannot be shrunk (old: 150 new: 50)`** from `99-destroy.yml`: the vSphere provider checks the
  configured disk sizes even on destroy. To rebuild a node with a smaller root disk, destroy with the size it has
  now (`-e cp_disk_gb=150`), then run `site.yml` with the new size in `overrides.yml`. A running VM's disk can
  only grow.
- **Docker and the lab DNS**: if the lab resolver lies inside Docker's default bridge
  `172.17.0.0/16`, bridged containers can't resolve names. The toolbox therefore builds and runs with
  host networking. That's why the build uses `docker buildx bake --allow=network.host`; plain
  `docker compose build` refuses the `network.host` entitlement.
