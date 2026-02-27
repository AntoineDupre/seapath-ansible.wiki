# Audit : Eliminer le pattern `shell: "{{ item }}"`

## Probleme

4 taches dans le repo executent des commandes arbitraires depuis des variables via le module `shell` ou `command` dans une boucle. Ce pattern :

- **Est un risque de securite** — tout utilisateur qui controle la variable d'inventaire peut executer du code arbitraire sur les hotes cibles en tant que root
- **Est impossible a auditer** — les commandes reelles ne sont pas visibles dans le playbook, seulement a l'execution
- **Contourne ansible-lint** — toutes les instances utilisent `tags: [skip_ansible_lint]` pour supprimer les avertissements
- **Est duplique** — 3 des 4 taches sont du code identique dans differents playbooks

### Playbook dupliqué Debian/OracleLinux/Yocto

- [playbooks/seapath_setup_prerequisdebian.yaml](https://github.com/seapath/ansible/blob/57d2e1ac331be74182517eceddb638ac8aed2ff1/playbooks/seapath_setup_prerequisdebian.yaml#L95)
- [playbooks/seapath_setup_prerequisoraclelinux](https://github.com/seapath/ansible/blob/57d2e1ac331be74182517eceddb638ac8aed2ff1/playbooks/seapath_setup_prerequisoraclelinux.yaml#L87) 
- [playbooks/seapath_setup_prerequisyocto](https://github.com/seapath/ansible/blob/57d2e1ac331be74182517eceddb638ac8aed2ff1/playbooks/seapath_setup_prerequisyocto.yaml#L59)

```yaml
- name: Run extra commands after upload
  shell: "{{ item }}"
  tags:
    - skip_ansible_lint
  loop: "{{ commands_to_run_after_upload }}"
  when: commands_to_run_after_upload is defined
```

La variable `commands_to_run_after_upload` est une liste de chaines de commandes shell arbitraires definies dans l'inventaire.

**Comment corriger**

Des commandes arbitraires sont elles vraiment necessaires ? Si oui, puisque les 3 playbooks prerequis ont la tache identique, l'extraire dans un role :

```yaml
# tasks/run_post_upload_commands.yml
- name: Run extra commands after upload
  ansible.builtin.shell:
    cmd: "{{ item }}"
  loop: "{{ commands_to_run_after_upload }}"
  when: commands_to_run_after_upload is defined
  changed_when: true
```

Puis dans chaque playbook :

```yaml
- name: Run post-upload commands
  ansible.builtin.import_tasks: tasks/run_post_upload_commands.yml
```



### Role d'expansion Ceph
- [roles/ceph_expansion_lv](https://github.com/seapath/ansible/blob/57d2e1ac331be74182517eceddb638ac8aed2ff1/roles/ceph_expansion_lv/tasks/main.yml#L112)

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



**Comment corriger**

 Remplacer par des commandes explicites

```yaml
- name: Resize ceph-osd
  ansible.builtin.command:
    cmd: >-
      /usr/bin/ceph-bluestore-tool bluefs-bdev-expand
      --path {{ ceph_expansion_lv_ceph_osd_number.files[0].path }}
  register: resize_result
  changed_when: "'already' not in resize_result.stdout"
```

