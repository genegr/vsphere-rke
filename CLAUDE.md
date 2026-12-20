# vsphere-rke

Ubuntu LTS VMs (`ubuntu_version`, 24.04 default) on vSphere (OpenTofu) → RKE2 (Ansible, lablabs.rke2) → vSphere CPI + CSI + SPBM StorageClass
→ MetalLB (L2) + RKE2's Traefik on a LoadBalancer IP.
`storage_backend` (vsphere | lvm | local-path) chooses stage 4: vSphere CPI + CSI, TopoLVM on an LVM thin pool on a
second node disk (`data_disk_gb`, VG made by role lvm_data in stage 2; snapshots), or local-path-provisioner. The
last two have no CPI/CSI account and use RKE2's built-in cloud controller; `vsphere_csi_enabled` is derived, never set; an empty `metallb_address_pool` makes `site.yml` skip stage 5 (Traefik stays on hostPort 80/443).
Operating and debugging procedures: the `vsphere-rke` skill (`.claude/skills/vsphere-rke/SKILL.md`).
Human docs: `README.md`.

## Hard rules
- **Everything runs in the toolbox container** (`docker compose run --rm toolbox …`) on the lab's jump box
  (address in `CLAUDE.local.md`). Never install tools on the jump box or in its home directory. The workstation
  only edits files and syncs them over. A new tool means a new pinned stage/ARG in `docker/Dockerfile`.
- **No lab-specific values in tracked files.** Hostnames, IPs, domains, datacenter/cluster/datastore names go in
  `inventory/group_vars/all/overrides.yml` (git-ignored, loaded after `main.yml`); operating notes per lab
  (jump box, vCenter quirks, shared objects) in `CLAUDE.local.md` (git-ignored). Docs use placeholders.
- **No shell scripts.** Use Ansible modules or OpenTofu resources. Sanctioned exceptions:
  - `govc sso.user.*` in `roles/vcenter_bootstrap/tasks/users.yml` and `99-destroy.yml`, because no module manages SSO users.
  - `library/vm_vapp_config.py`, a custom module, because no module removes vApp config.
- **Least privilege.** Stage 1 is the only place that uses the SSO admin. Stage 2 authenticates as the
  provisioner and stage 4 as the CSI account. When something fails with NoPermission, add the *specific*
  privilege to `roles/vcenter_bootstrap/defaults/main.yml`. Update `docs/vcenter-user-profiles.md` (the
  human-facing matrix) and record why in `.claude/skills/vsphere-rke/references/privileges.md`. Then run
  `playbooks/vcenter-access.yml` to apply and verify. Never add `VirtualMachine.*` to a role granted on
  the cluster with propagation, because VMs inherit through resource pools.
- **Secrets never on a command line.** `community.general.terraform` echoes the full `-var` list on failure, so
  pass secrets as `TF_VAR_*` through `environment:`. Use `no_log: true` on tasks that carry passwords.
- **Pin every version**: Dockerfile ARGs, `docker/requirements.{txt,yml}`, `tofu/nodes/versions.tf`, `group_vars`.
- **Tofu and Ansible stay on their latest stable releases.** Before a deploy, an image rebuild or a change to the
  toolbox, check upstream for the latest stable versions of: OpenTofu (`TOFU_VERSION`), the tofu providers
  (`tofu/nodes/versions.tf`, then refresh `.terraform.lock.hcl`), ansible-core and the Python libs it uses
  (`requirements.txt`), and every collection/role in `requirements.yml` (lablabs.rke2 included). Bump the pins,
  rebuild, and re-verify (second run `changed=0`, smoke tests). Read the changelog before a major bump. If a major
  can't be taken yet, say why and record it here.
  - **Held back:** Helm stays on the latest 3.x (user decision, 2026-12-16). Helm 4 switches new releases to
    server-side apply, and the lab profile without MetalLB/CPI deploys no chart, so the change can't be verified.
- **Simple Jinja.** A person reading a task must see what it does: one idea per expression (a lookup, one or
  two filters, or one `if … else`); past that, add tasks. Build lists with a `set_fact` loop (start it, add one
  item per iteration with task `vars:`), never a `{% for %}`/`append` inside an expression; write data as YAML
  in `vars:` instead of Jinja dict literals (keep a `{key: value}` expression only where the key is a variable);
  split long conditions into named task vars. Check a rewrite by rendering old and new on the same inputs.
- **Idempotent**: a second run of any stage must report no changes. Use declarative modules, and give
  command tasks `changed_when` guards.
- **Never commit** `.state/`, `inventory/group_vars/all/vault.yml`, `inventory/group_vars/all/overrides.yml`,
  `CLAUDE.local.md` or `inventory/nodes.generated.yml`.

## Layout
```
compose.yaml, docker/            toolbox image (all tools pinned) — host networking (lab DNS overlaps docker0)
ansible.cfg                      inventory=inventory/, library=library/, ssh key .state/ssh/id_ed25519
inventory/hosts.yml              localhost + empty rke2_servers/rke2_agents groups
inventory/nodes.generated.yml    written by tofu (local_file) — node name -> IP
inventory/group_vars/all/        main.yml (all settings, generic defaults), overrides.yml (lab values, untracked),
                                 vault.yml (encrypted secrets)
inventory/group_vars/k8s_cluster.yml   lablabs.rke2 settings
playbooks/01..05, site.yml, 99-destroy.yml
playbooks/vcenter-access.yml     users + roles + folder + permissions only, then verifies effective privileges
playbooks/tools/govc.yml         govc with vault credentials (admin/prov/csi)
docs/vcenter-user-profiles.md    minimum vCenter profiles (human-facing matrix)
roles/vcenter_bootstrap          users, roles (privilege lists in defaults), folder, datastores, storage policy, permissions, template
roles/nodes                      ssh keypair + tofu apply/destroy + inventory refresh
roles/node_prep                  identity check, apt upgrade, multipath blacklist, reboot
roles/vsphere_cpi_csi            CPI (helm) + CSI (manifest) + StorageClass + VolumeSnapshotClass + smoke test (storage_backend: vsphere)
roles/lvm_data                   stage 2: VG + thin pool on the empty data disk (storage_backend: lvm)
roles/topolvm                    TopoLVM chart + StorageClass + VolumeSnapshotClass + snapshot/restore smoke test (lvm)
roles/local_path                 local-path-provisioner (pinned manifest + sha256) as default class + smoke test (local-path); remove.yml takes it off an lvm cluster
roles/metallb                    MetalLB chart (no frr-k8s) + IPAddressPool + L2Advertisement
roles/traefik                    HelmChartConfig for rke2-traefik (Deployment + LoadBalancer IP) + whoami smoke test
tofu/nodes                       vsphere_virtual_machine for_each over cp/worker map, cloud-init templates
library/vm_vapp_config.py        removes OVA vApp options from the template VM
```
**Adding a variable that tofu uses:** set the default in `group_vars/all/main.yml`, pass it in
`roles/nodes/tasks/main.yml` `variables:`, and declare it in `tofu/nodes/variables.tf`.

## Environment
Lab specifics (jump box, vCenter, SSO domain, datacenter/cluster/datastore names, network, shared objects) are in
`CLAUDE.local.md`; the matching variables are in `inventory/group_vars/all/overrides.yml`. Both are git-ignored.
- The SSO domain is not necessarily `vsphere.local`: principals are written `DOMAIN.UPPER\user` in permissions and
  `user@domain` for logins.
- vCenter may be shared with other teams, so everything we create is `{{ cluster_name }}`-prefixed, except the
  Ubuntu template, one per release (`rke2-ubuntu-<codename>-tpl`) and shared by the clusters in its folder. Don't touch
  objects without that prefix.

## Known gotchas (all verified)
- **Docker DNS**: if the lab DNS server lies inside docker0's `172.17.0.0/16`, bridged containers can't resolve names,
  so the build and runs use host networking. Build
  with `docker buildx bake -f compose.yaml --allow=network.host toolbox`, because `docker compose build` can't grant the entitlement.
- **The image's ANSIBLE_ROLES_PATH overrides ansible.cfg**, so compose sets it to `/work/roles:/usr/share/ansible/roles`.
- **community.vmware 7.x** removed `vcenter_folder` (use `vmware.vmware.folder`) and deprecated the tag modules
  (use `vmware.vmware.tag_categories/tags/tag_associations`).
- **OVA vApp ISO transport**: the vSphere provider refuses to clone it without a client CD-ROM, and it would also
  let cloud-init's OVF datasource win over guestinfo. The template has its vApp config removed (`vm_vapp_config`).
- **The provider needs `VirtualMachine.Config.Rename`** for its post-clone reconfigure. Without it the clone is
  deleted again with a bare "Permission ... denied". Debug with `-e tofu_debug=true`.
- **DHCP + simultaneous reboots scramble IPs**: systemd-networkd sends a RELEASE on shutdown by default. cloud-init
  writes a networkd drop-in with `SendRelease=no` (DHCP mode only), and `node_prep/identity.yml` asserts that the
  hostname equals the inventory name before and after the reboot. RKE2 node names come from the inventory.
- **CPI chart always renders zone labels**: keep `cpi_region_tag_category`/`cpi_zone_tag_category` empty unless
  hosts/VMs carry those tags. Otherwise nodes never get a providerID.
- **CSI v3.7.4 controller affinity uses `Exists`** on `node-role.kubernetes.io/control-plane`, so RKE2's
  `"true"` label works without a patch.
- **SPBM needs namespace-qualified associable types** (vCenter 8.0.3, both labs): a tag category whose
  associable types are stored as bare `Datastore`/`StoragePod` is invisible to SPBM, and PbmCreate fails with
  `Unrecognized capability`. They must be stored as `urn:vim25:Datastore`/`urn:vim25:StoragePod`, which is what
  the vSphere Client writes. REST shows the bare names either way, `vmware.vmware.tag_categories` and govc only
  write bare names, so stage 1 creates (POST) or re-qualifies (PATCH) the category through the REST API with
  `ansible.builtin.uri`. Details in the skill.
- **Tag categories are ACL'd through global permissions.** vpxd-svcs logs a `System.Read` denial roughly every
  5 min for `svc-<cluster>-csi` on every tag category. This is harmless without CSI topology. Only add a global
  read-only permission for the CSI user if topology/zones are enabled.
- **Traefik comes from RKE2**, not from our own chart: `rke2_ingress_controller: traefik` (stage 3) deploys
  `rke2-traefik` as a DaemonSet with hostPort 80/443; stage 5's `HelmChartConfig` (same name, `kube-system`) turns it
  into a Deployment behind a `LoadBalancer` service. In that chart the service type is `service.spec.type`, and
  `hostPort: null` drops the host ports. Switching the ingress controller in stage 3 makes RKE2 uninstall the
  other one (ingress-nginx was removed cleanly).
- **MetalLB 0.16 enables frr-k8s by default** (FRR DaemonSet, ~170 MiB per node, BGP only); `metallb_frrk8s: false`
  keeps the speaker in native mode, which is all L2 needs. L2 ARP replies use the node's own MAC, so the port
  group needs no forged transmits / MAC changes.
- **Ubuntu 26.04 + containerd ≤ 2.3.7: no signals inside containers.** Ubuntu sets
  `kernel.apparmor_restrict_unprivileged_unconfined=1`, which makes runc's profile change a stack
  (`cri-containerd.apparmor.d//&unconfined`); containerd's default profile only allows signals to the plain label,
  so `kill` inside a container gets EACCES and a fresh MariaDB/PostgreSQL never finishes its first start (dmesg:
  `apparmor="DENIED" operation="signal" … peer="cri-containerd.apparmor.d//&unconfined"`). Already-initialised
  databases restart fine, which hides it. `node_prep` sets the sysctl to 0 in `/etc/sysctl.d/90-rke2-apparmor.conf`
  only while `rke2_version` is below v1.37.4 (`node_apparmor_signal_workaround`, containerd/containerd#14485);
  bumping `rke2_version` to v1.37.4+ (containerd 2.3.8) makes stage 3 remove it, and Ubuntu's default returns at
  the next reboot. When that bump is done, delete the workaround tasks and this entry.
- **lablabs.rke2 kubeconfig download** reports `changed` on every run. This is the only accepted non-idempotent task.
- **SSO password expiry** (90 days by default) breaks both service accounts. Rotate with
  `--tags users -e sso_reset_passwords=true`, then re-run stage 4.
