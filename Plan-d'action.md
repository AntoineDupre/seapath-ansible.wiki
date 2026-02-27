Audit: 

Les secrets dans les inventaires: Vault


## /!\ Securité:
### Ajouter `no_log: true` à toutes les tâches qui manipulent des secrets ou des mots de passe.

Lorsque Ansible exécute une tâche, il enregistre l’ensemble des paramètres de la tâche (entrée et sortie) dans  `stdout` ainsi que dans le fichier `ansible.log`. Si une tâche manipule un mot de passe ou une clé secrète, celui-ci apparaît en clair dans: 
- La sortie terminal de la personne qui exécute le playbook
- Le fichier `ansible.log` sur le disque
- Les logs de CI/CD (GitHub Actions, Jenkins, etc.)
- Le contenu des variables enregistrées si elles sont affichées via `debug`

L’ajout de `no_log: true` indique à Ansible de masquer les entrées et sorties de la tâche dans tous les logs.


**Plan d'action:**

- Régler dans la PR: https://github.com/seapath/ansible/pull/880
- L'utilisation de `no_log: true` doit etre intégrer pour les roles a venir
- Considérer dans le futur les bonnes pratiques pour protéger les secrets des inventaires.


### Excecution de commande dans des scripts.

La tache snmp déploie un cron job qui s'exécute toutes les 5 minutes.
- Ce job est exécuté avec l'utilisateur `root`, il devrait avoir son utilisateur propre
- Ce exécute un long script python, qui:
  - ne contient pas de test
  - ne gere pas les erreurs
  - exécute des commandes définient comme des String via des shell subprocess
  - hardcode beaucoup de chose
  - ...

Ce script: 
 - n'est pas de la qualité d'un script de production
 - contient beaucoup de faille de sécurité
 - ne contient aucune gestion d'erreur
 - n'est pas testé
 - est exécuté périodiquement en temps que `root`

Voir issue: https://github.com/seapath/ansible/issues/833#issuecomment-3973115984

**Plan d'action:**
- Critique: Script a revoir entièrement

**Refactoring**

- Add unitest for each refactored role
- Identify critical role and add unitest

Difficile de refactor sans test, donc l'approche c'est d'essayer d'ajouter des tests lorsque l'on refactor pour garantir justement que le comportement d'origine est respecté. Difficile d'etre sur de ne pas casser quelque chose sans test
Test = grarantie de focntionnalité.

- Replace `changed_when: true` with conditional logic across all roles

- Extract duplicate code into shared roles/task files

**idepempotency**

  Approach with state description / not task
  Exemple wipe
  Use ansible tools to describe a state, and dont rely on script action. Even if a scipt perform something, it has to be describe as a state: https://github.com/seapath/ansible/pull/877
  Eliminate `shell: "{{ item }}"` pattern
  

tag
Mettre des tags partout
Ex :
tags: [vim], [logging], [accounts], [grub], [network] Ça permet de faire --tags logging ou --skip-tags network.
Marquer le role non idempotent pour pouvoir les desactiver.



Acces dictionnary value using key as attribute


Refactoring task shall be done in parallele of molecule testing. Molecule 

Molecule


Q&A
Enable `fqcn-builtins` linting and migrate module names
Split large task files (cephadm, debian_hardening, debian)
Workflow proposal: Using pre-commit for Lint enforcement
imporbe linter (yaml, unnamed-task, file permissions
Refactor pipeline


Amelioration


