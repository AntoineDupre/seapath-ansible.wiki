
## Probleme

**104 taches** dans le depot utilisent `changed_when: true`, ce qui marque inconditionnellement chaque execution comme "modifiee". Cela casse le modele d'idempotence d'Ansible :

- **Impossible de savoir si une execution de playbook a reellement modifie quelque chose** — chaque execution rapporte des changements
- **Les handlers se declenchent toujours** — les taches qui font `notify` a un handler le declenchent a chaque execution, meme quand rien n'a change
- **La piste d'audit est inutile** — le mode `--check` et les rapports de changements deviennent sans signification

L'approche correcte est d'inspecter la sortie de la commande et de ne rapporter un changement que lorsque quelque chose a reellement change.

## Comment corriger

### Pattern 1 : Les commandes en lecture seule doivent utiliser `changed_when: false`

Les commandes qui ne font que **consulter** l'etat ne modifient jamais rien :

```yaml
# AVANT
- name: Get root user's home directory
  shell:
    cmd: set -o pipefail && getent passwd root | cut -d ':' -f6
    executable: /bin/bash
  register: result
  changed_when: true       # FAUX — c'est en lecture seule

# APRES
- name: Get root user's home directory
  shell:
    cmd: set -o pipefail && getent passwd root | cut -d ':' -f6
    executable: /bin/bash
  register: result
  changed_when: false      # Cette commande ne modifie jamais rien
```

**Taches concernees :**

| Fichier | Ligne | Tache |
|---------|-------|-------|
| `roles/add_libvirtadmin_user/tasks/main.yml` | 39 | Get root user's home directory |
| `roles/backup_restore/tasks/main.yml` | 29 | Check configuration of backup-restore.sh |
| `playbooks/replace_machine_shrink_mgr.yaml` | 62 | Save mgr dump output |

### Pattern 2 : Les commandes avec une sortie detectable doivent utiliser une logique conditionnelle

De nombreuses commandes produisent une sortie qui indique si un changement a eu lieu :

```yaml
# AVANT
- name: Install cephadm
  command: /tmp/cephadm install
  changed_when: true

# APRES
- name: Install cephadm
  command: /tmp/cephadm install
  register: cephadm_install_result
  changed_when: "'already' not in cephadm_install_result.stdout"
```

```yaml
# AVANT
- name: Create RBD pool if it doesn't exist
  command: ceph osd pool create rbd
  changed_when: true

# APRES
- name: Create RBD pool if it doesn't exist
  command: ceph osd pool create rbd
  register: pool_create_result
  changed_when: "'already exists' not in pool_create_result.stderr"
```

### Pattern 3 : Les handlers doivent toujours rapporter un changement (acceptable)

Les handlers sont **concus** pour ne s'executer que lorsqu'ils sont notifies, donc `changed_when: true` est acceptable ici puisqu'ils ne s'executent que lorsqu'une tache declencheuse a reellement change :

```yaml
# Ceux-ci sont OK — les handlers ne s'executent que lorsqu'ils sont notifies
- name: Update-grub
  command: update-grub
  changed_when: true    # Acceptable dans un handler
```

### Pattern 4 : Les operations ponctuelles gardees par `when:` sont acceptables

Si une tache a deja une condition `when:` qui empeche la re-execution, `changed_when: true` est moins nuisible mais reste imprecis :

```yaml
# Moins critique — le garde when: empeche les re-executions
- name: Bootstrap Ceph cluster
  command: cephadm bootstrap ...
  when: cephadm_do_bootstrap
  changed_when: true    # Acceptable si when: empeche la re-execution
```

## Inventaire complet de toutes les instances

### Roles (73 instances)

| Fichier | Tache | Categorie |
|---------|-------|-----------|
| [`roles/add_libvirtadmin_user/tasks/main.yml`](https://github.com/seapath/ansible/blob/6ec11580566ef0296d0c79913af1393252abfb5d/roles/add_libvirtadmin_user/tasks/main.yml#L39)| Get root user's home directory | Lecture seule, devrait etre `false` |
| `roles/backup_restore/tasks/main.yml` | 29 | Check configuration of backup-restore.sh | Lecture seule, devrait etre `false` |
| `roles/centos/handlers/main.yml` | 20 | Update Grub | Handler, acceptable |
| `roles/centos_hypervisor/tasks/main.yml` | 184 | Load seapath-rt-host tuned profile | Necessite un conditionnel |
| `roles/centos_hypervisor/tasks/main.yml` | 189 | Unload tuned profile | Necessite un conditionnel |
| `roles/centos_physical_machine/handlers/main.yml` | 16 | Rebuild initramfs if necessary | Handler, acceptable |
| `roles/ceph_expansion_lv/tasks/main.yml` | 74 | Resize Ceph OSD with bluestore tool | Necessite un conditionnel |
| `roles/ceph_expansion_lv/tasks/main.yml` | 116 | Resize ceph-osd | Necessite un conditionnel |
| `roles/ceph_expansion_vg/tasks/main.yml` | 49 | Extend partitions | Necessite un conditionnel |
| `roles/ceph_expansion_vg/tasks/main.yml` | 53 | Resize PVs | Necessite un conditionnel |
| `roles/ceph_prepare_installation/tasks/main.yml` | 31 | Refresh LVM VG | Necessite un conditionnel |
| `roles/ceph_prepare_installation/tasks/main.yml` | 40 | Cleanup Ceph LV with ceph-volume | Ponctuel, acceptable |
| `roles/ceph_prepare_installation/tasks/main.yml` | 54 | Cleanup Ceph OSD disks | Ponctuel, acceptable |
| `roles/ceph_prepare_installation/tasks/main.yml` | 60 | Cleanup Ceph lvm's partition | Ponctuel, acceptable |
| `roles/cephadm/tasks/main.yml` | 62 | Install cephadm repository | Necessite un conditionnel |
| `roles/cephadm/tasks/main.yml` | 67 | Install cephadm | Necessite un conditionnel |
| `roles/cephadm/tasks/main.yml` | 72 | Install ceph-common package | Necessite un conditionnel |
| `roles/cephadm/tasks/main.yml` | 165 | Tag ceph image for local registry | Necessite un conditionnel |
| `roles/cephadm/tasks/main.yml` | 170 | Push ceph image to local registry | Necessite un conditionnel |
| `roles/cephadm/tasks/main.yml` | 217 | Bootstrap Ceph cluster | Ponctuel, garde par `when:` |
| `roles/cephadm/tasks/main.yml` | 283 | Add hosts to Ceph orchestrator | Necessite un conditionnel |
| `roles/cephadm/tasks/main.yml` | 331 | Zap the volume on nodes that need OSDs | Ponctuel, acceptable |
| `roles/cephadm/tasks/main.yml` | 345 | Add OSD daemon on nodes | Necessite un conditionnel |
| `roles/cephadm/tasks/main.yml` | 369 | Create RBD pool | Necessite un conditionnel |
| `roles/cephadm/tasks/main.yml` | 376 | Enable RBD application on the pool | Necessite un conditionnel |
| `roles/cephadm/tasks/main.yml` | 392 | Create CephX user client.libvirt | Garde par `when:` |
| `roles/cephadm/tasks/main.yml` | 400 | Update CephX user client.libvirt | Garde par `when:` |
| `roles/ci_centos/tasks/main.yaml` | 49 | Launch cukinia tests | Tache CI, priorite basse |
| `roles/ci_cleanup_varlog/tasks/main.yml` | 7 | Wipe the /var/log/ directory content | Tache CI, priorite basse |
| `roles/ci_reinstalliso/tasks/main.yml` | 29 | Set next boot entry to DVD-ROM | Ponctuel, acceptable |
| `roles/ci_restore_snapshot/tasks/main.yml` | 21 | Update grub | Type handler, acceptable |
| `roles/ci_restore_snapshot/tasks/main.yml` | 25 | Merge lvm snapshot | Ponctuel, acceptable |
| `roles/ci_restore_snapshot/tasks/main.yml` | 31 | Refresh LVM | Necessite un conditionnel |
| `roles/ci_yocto/clean_arm_machines/tasks/main.yaml` | 21 | Execute Swupdate | Ponctuel, acceptable |
| `roles/ci_yocto/clean_arm_machines/tasks/main.yaml` | 33 | Unmount overlays | Necessite un conditionnel |
| `roles/ci_yocto/run_tests/tasks/main.yaml` | 18 | Launch cukinia tests | Tache CI, priorite basse |
| `roles/configure_ha/tasks/main.yml` | 46 | Generating corosync authkey | Necessite un conditionnel (verifier si le fichier existe) |
| `roles/configure_ha/tasks/main.yml` | 133 | Disable stonith | Necessite un conditionnel |
| `roles/configure_libvirt_rdb_secret/tasks/main.yml` | 59 | Create libvirt rbd secret | Garde par `when:` |
| `roles/configure_libvirt_rdb_secret/tasks/main.yml` | 66 | Set key in libvirt secret | Garde par `when:` |
| `roles/debian/handlers/main.yml` | 24 | Update-grub | Handler, acceptable |
| `roles/debian_grub_bootcount/handlers/main.yml` | 9 | Rebuild initramfs if necessary | Handler, acceptable |
| `roles/debian_grub_bootcount/handlers/main.yml` | 13 | Update-grub | Handler, acceptable |
| `roles/debian_grub_bootcount/tasks/main.yml` | 174 | Create /boot/efi/bootcountenv | Necessite un conditionnel |
| `roles/debian_hardening/handlers/main.yml` | 7 | Update sysfs values using sysctl | Handler, acceptable |
| `roles/debian_hardening/tasks/main.yml` | 383 | Update grub | Necessite un conditionnel |
| `roles/debian_hypervisor/tasks/main.yml` | 171 | Load seapath-rt-host tuned profile | Necessite un conditionnel |
| `roles/debian_hypervisor/tasks/main.yml` | 176 | Unload tuned profile | Necessite un conditionnel |
| `roles/debian_physical_machine/handlers/main.yml` | 16 | Rebuild initramfs if necessary | Handler, acceptable |
| `roles/deploy_cephfs/tasks/main.yml` | 28 | Create CephFS volume | Necessite un conditionnel |
| `roles/deploy_python3_setup_ovs/tasks/main.yml` | 17 | Install python3-setup-ovs | Necessite un conditionnel |
| `roles/deploy_vm_manager/tasks/main.yml` | 17 | Install vm_manager | Necessite un conditionnel |
| `roles/deploy_vms_standalone/tasks/main.yml` | 27 | Undefine VM | Necessite un conditionnel |
| `roles/iptables/handlers/main.yml` | 9 | Reload iptables rules | Handler, acceptable |
| `roles/network_clusternetwork/tasks/main.yml` | 20-35 | Configuration bridge OVS (6 taches) | Necessite un conditionnel |
| `roles/network_configovs/tasks/main.yml` | 33 | Run extra ovs-vsctl commands | Necessite un conditionnel |
| `roles/network_netplan/handlers/main.yml` | 3 | Apply Netplan configuration | Handler, acceptable |
| `roles/network_sriovpool/tasks/main.yml` | 23 | Create libvirt SRIOV network pool | Necessite un conditionnel |
| `roles/network_sriovpool/tasks/main.yml` | 26 | AutoStart libvirt SRIOV network pool | Necessite un conditionnel |
| `roles/network_sriovpool/tasks/main.yml` | 29 | Start libvirt SRIOV network pool | Necessite un conditionnel |
| `roles/oraclelinux/handlers/main.yml` | 18 | Update-grub | Handler, acceptable |
| `roles/oraclelinux_physical_machine/handlers/main.yml` | 16 | Rebuild initramfs if necessary | Handler, acceptable |
| `roles/update/tasks/main.yaml` | 27 | Set hypervisor in maintenance mode | Necessite un conditionnel |
| `roles/update/tasks/main.yaml` | 43 | Apply update | Ponctuel, acceptable |
| `roles/update/tasks/main.yaml` | 64 | Unset maintenance mode | Necessite un conditionnel |
| `roles/yocto/kernel_params/tasks/main.yaml` | 27 | Mount the boot partition | Necessite un conditionnel |
| `roles/yocto/kernel_params/tasks/main.yaml` | 36 | Umount the boot partition | Necessite un conditionnel |

### Playbooks (31 instances)

| Fichier | Ligne | Tache | Categorie |
|---------|-------|-------|-----------|
| `playbooks/ci_prepare_VMs.yaml` | 32 | Load tuned profile | Necessite un conditionnel |
| `playbooks/cluster_setup_ceph.yaml` | 59 | Disable Ceph mgr restful module | Necessite un conditionnel |
| `playbooks/cluster_setup_ceph.yaml` | 68 | Disable rbd lock | Necessite un conditionnel |
| `playbooks/replace_machine_remove_machine_cephadm.yaml` | 27 | Remove machine from pacemaker | Ponctuel, acceptable |
| `playbooks/replace_machine_remove_machine_cephadm.yaml` | 33 | Remove machine from ceph cluster | Ponctuel, acceptable |
| `playbooks/replace_machine_shrink_mgr.yaml` | 62 | Save mgr dump output | Lecture seule, devrait etre `false` |
| `playbooks/replace_machine_shrink_mgr.yaml` | 112 | Ensure mgr is stopped | Lecture seule, devrait etre `false` |
| `playbooks/replace_machine_shrink_osd.yaml` | 199 | Close dmcrypt close on devices | Necessite un conditionnel |
| `playbooks/replace_machine_shrink_osd.yaml` | 223 | Use ceph-volume lvm zap | Ponctuel, acceptable |
| `playbooks/replace_machine_shrink_pacemaker.yaml` | 16 | Remove pacemaker node | Ponctuel, acceptable |
| `playbooks/seapath_update_debian.yaml` | 26 | Disable password protection | Necessite un conditionnel |
| `playbooks/seapath_update_debian.yaml` | 31 | Enable Grub Boot Count | Necessite un conditionnel |
| `playbooks/seapath_update_debian.yaml` | 53 | Remove snapshot if success | Ponctuel, acceptable |
| `playbooks/seapath_update_debian.yaml` | 63 | Enable grub password protection | Necessite un conditionnel |
| `playbooks/seapath_update_yocto_cluster.yaml` | 14 | Set hypervisor in maintenance mode | Necessite un conditionnel |
| `playbooks/seapath_update_yocto_cluster.yaml` | 30 | Apply update | Ponctuel, acceptable |
| `playbooks/seapath_update_yocto_cluster.yaml` | 49 | Unset maintenance mode | Necessite un conditionnel |
| `playbooks/seapath_update_yocto_standalone.yaml` | 19 | Apply update | Ponctuel, acceptable |
| `playbooks/test_run_cukinia.yaml` | 42 | Run tests | Tache CI, priorite basse |
| `playbooks/test_run_cukinia.yaml` | 65 | Run tests cluster test | Tache CI, priorite basse |

## Priorite

| Categorie | Nombre | Action |
|-----------|--------|--------|
| **Necessite une logique conditionnelle** | ~45 | Priorite haute — corriger avec des conditions basees sur la sortie |
| **Lecture seule, devrait etre `false`** | ~5 | Correction rapide — changer `true` en `false` |
| **Handler, acceptable** | ~15 | Aucune action necessaire |
| **Garde par `when:`, acceptable** | ~10 | Priorite basse — ameliorer si pratique |
| **Ponctuel / tache CI** | ~20 | Priorite basse |