# Audit : Eliminer le pattern `shell: "{{ item }}"`

## Probleme

4 taches dans le repo executent des commandes arbitraires depuis des variables via le module `shell` ou `command` dans une boucle. Ce pattern :

- **Est un risque de securite** — tout utilisateur qui controle la variable d'inventaire peut executer du code arbitraire sur les hotes cibles en tant que root
- **Est impossible a auditer** — les commandes reelles ne sont pas visibles dans le playbook, seulement a l'execution
- **Contourne ansible-lint** — toutes les instances utilisent `tags: [skip_ansible_lint]` pour supprimer les avertissements
- **Est duplique** — 3 des 4 taches sont du code identique dans differents playbooks

### Playbook dupliqué Debian/OracleLinux/Yocto

**Fichier :** `playbooks/seapath_setup_prerequisdebian.yaml:95`
**Fichier :** `playbooks/seapath_setup_prerequisoraclelinux.yaml:87`
**Fichier :** `playbooks/seapath_setup_prerequisyocto.yaml:59`

```yaml
- name: Run extra commands after upload
  shell: "{{ item }}"
  tags:
    - skip_ansible_lint
  loop: "{{ commands_to_run_after_upload }}"
  when: commands_to_run_after_upload is defined
```

La variable `commands_to_run_after_upload` est une liste de chaines de commandes shell arbitraires definies dans l'inventaire.

## Comment corriger

### Remplacer par des taches explicites ou une liste de commandes validee

**Option A — Si la liste de commandes est courte et connue :** remplacer par des taches explicites dans un fichier de taches partage :

```yaml
# tasks/post_upload_commands.yml
- name: Restart specific service after upload
  ansible.builtin.systemd:
    name: "{{ item }}"
    state: restarted
  loop: "{{ services_to_restart_after_upload | default([]) }}"
  when: services_to_restart_after_upload is defined

- name: Run post-upload script
  ansible.builtin.command:
    cmd: "{{ post_upload_script }}"
  when: post_upload_script is defined
  changed_when: false
```

**Option B — Si des commandes arbitraires sont vraiment necessaires :** ajouter une validation et `no_log` :

```yaml
- name: Run extra commands after upload
  ansible.builtin.shell:
    cmd: "{{ item }}"
  loop: "{{ commands_to_run_after_upload }}"
  when: commands_to_run_after_upload is defined
  no_log: true
  changed_when: true
```

Cela empeche au minimum les commandes d'apparaitre dans les logs.

**Option C — Extraire dans un script :** mettre toutes les commandes post-upload dans un seul script deploye sur l'hote :

```yaml
- name: Deploy post-upload script
  ansible.builtin.template:
    src: post_upload.sh.j2
    dest: /tmp/post_upload.sh
    mode: '0755'
  when: commands_to_run_after_upload is defined

- name: Run post-upload script
  ansible.builtin.command:
    cmd: /tmp/post_upload.sh
  when: commands_to_run_after_upload is defined
  changed_when: true
```

### Dedupliquer le code partage

Puisque les 3 playbooks prerequis ont la tache identique, l'extraire dans un fichier de taches partage :

```yaml
# tasks/run_post_upload_commands.yml
- name: Run extra commands after upload
  ansible.builtin.shell:
    cmd: "{{ item }}"
  loop: "{{ commands_to_run_after_upload }}"
  when: commands_to_run_after_upload is defined
  no_log: true
  changed_when: true
```

Puis dans chaque playbook :

```yaml
- name: Run post-upload commands
  ansible.builtin.import_tasks: tasks/run_post_upload_commands.yml
```



### Role d'expansion Ceph

**Fichier :** `roles/ceph_expansion_lv/tasks/main.yml:112`

```yaml
- name: Resize ceph-osd
  command: "{{ item }}"
  with_items:
    - "/usr/bin/ceph-bluestore-tool bluefs-bdev-expand --path {{ ceph_expansion_lv_ceph_osd_number.files[0].path }}"
    - "/usr/bin/ceph-bluestore-tool bluefs-bdev-expand --path {{ ceph_expansion_lv_ceph_osd_number.files[0].path }}"
  changed_when: true
```

Cette instance presente egalement :
- L'utilisation de `with_items:` obsolete au lieu de `loop:`
- L'execution de la meme commande deux fois (probablement une erreur de copier-coller)
- L'utilisation de `changed_when: true` (voir AUDIT_CHANGED_WHEN_FR.md)


### Remplacer par des commandes explicites

```yaml
# AVANT — meme commande repetee deux fois via boucle
- name: Resize ceph-osd
  command: "{{ item }}"
  with_items:
    - "/usr/bin/ceph-bluestore-tool bluefs-bdev-expand --path {{ path }}"
    - "/usr/bin/ceph-bluestore-tool bluefs-bdev-expand --path {{ path }}"

# APRES — une seule commande explicite (supprimer le doublon)
- name: Resize ceph-osd
  ansible.builtin.command:
    cmd: >-
      /usr/bin/ceph-bluestore-tool bluefs-bdev-expand
      --path {{ ceph_expansion_lv_ceph_osd_number.files[0].path }}
  register: resize_result
  changed_when: "'already' not in resize_result.stdout"
```

