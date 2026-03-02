- securité
- Q&A (Q&A et CI)
- Refactoring
 - Model Production Friendly (tags, --check, sélection, preparation inventaire, ajout default )
 - Structure: description action -> description etat (anti pattern, cas de commande, description etat ansible)
 - Structure: simplification roles (supression role ci, structure, duplication ...)
   objectif: idempotency
 -> ajout de test
 -> changed_when


Plan d'action
 - Régler tache de sécurité
 - Q&A a ne pas tarder, probleme pr en cours (a planifier ?)
 - refcatoring:
1) intriduire les bonnes pratiques et molecule dans les roles a venir
2) idenfier tache mal construite + identifier tache critique pour restructuration

1 -ajout test (pas toujours possible) 2 - séparation structure - 3 Idempotency: tache action / tache état + change_when + explicit tag non idempotent.

3) tache global sur projet (default)




## /!\ Securité:

### Les secrets dans les inventaires: Ansible Vault:
Le projet ne semble pas etre concerné pour le moment. Il est important de s'assurer qu'il n'existe pas de clés ou de secret acessible dans la configuration (génralement dans les inventaires.).

Il est important néanmoins de connaitre `Ansible vault` qui permet de sécuriser les secrets en cas de besoin, ou dans l'écriture d'inventaires clients.

### Secret dans les logs.
Ajouter `no_log: true` à toutes les tâches qui manipulent des secrets ou des mots de passe.

Lorsque Ansible exécute une tâche, il enregistre l’ensemble des paramètres de la tâche (entrée et sortie) dans  `stdout` ainsi que dans le fichier `ansible.log`. Si une tâche manipule un mot de passe ou une clé secrète, celui-ci apparaît en clair dans: 
- La sortie terminal de la personne qui exécute le playbook
- Le fichier `ansible.log` sur le disque
- Les logs de CI/CD (GitHub Actions, Jenkins, etc.)
- Le contenu des variables enregistrées si elles sont affichées via `debug`

L’ajout de `no_log: true` indique à Ansible de masquer les entrées et sorties de la tâche dans tous les logs.  ([doc](https://docs.ansible.com/projects/ansible/latest/reference_appendices/logging.html#protecting-sensitive-data-with-no-log))


### Excecution de commande dans des scripts.

La tache snmp déploie un cron job qui s'exécute toutes les 5 minutes.
- Ce job n'a pas son propre utilisateur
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

[Problème détaillé](https://github.com/AntoineDupre/seapath-ansible/wiki/Risque-d'injection-de-commande-dans-%60snmp_getdata.py%60)

[Issue upstream](https://github.com/seapath/ansible/issues/833#issuecomment-3973115984)

## Q&A et CI

### Linter
`ansible-lint` est un linter qui verifie la structure des fichiers yaml et qui vérifie que le projet respecte les conventions, les standards et bonnes pratiques d'ansible.

Des vérifications sont désactivé, et devrait être réactiver afin d'améliorer la qualité global. En terme de qualité, il faut considéré la mentra suivante: 
```
If a rule is not automatically check in your code, it's not your rule.
```

Les règles désactivé sont:
| Regle | Raison | Commentaire |
| ----- | ------ | ----------- |
| unnamed-task | Correspond aux taches de debug | La règle ne devrait pas etre désactivé globalement, mais devrait être explicitement désactiver via `# noqa: ` dans le code |
| yaml | Correspond aux erreurs de plus de 80 caractères par ligne | La règle des 80 characteres doit etre désactivées dans `.yamllint` au lieu de désactiver tous le linter yaml |
| fqcn-builtins | Version d'ansible trop vieille a cause `ceph-ansible`| La version d'ansible est maintenant 2.16 et permet d'activer cette régle. [(Analyse détaillée)](https://github.com/AntoineDupre/seapath-ansible/wiki/Q&A-FQCN)
| file permissions | Doit être fait fichier par fichier | Difficile à réaliser. Les permissions des fichiers vont dépandre des `umask` des OS utilisé. Ne devrait pas être désactivé et devrait faire l'objet d'un `# noqa` explicit |

Les cas d'usages qui ont amené a désactiver les règle de linter ne justifie pas de désactiver la totalité des vérifications. Il est recommendé de ciblé des règles spécifique (comme les 80 charactere par ligne) ou de désactiver explicitment dans le code via `# noqa` les lignes spécifiques où certaines vérification ne doivent pas etre effectuée.

### Ajout de `pre-commit`

`pre-commit` est un outil exécuté avant chaque commit sur la machine du développeur.  
Il permet d’exécuter automatiquement les linters (par exemple `ansible-lint`, `yamllint`) avant que le code ne soit validé.

Au lieu de découvrir les problèmes uniquement après un push ou lors de l’ouverture d’une Pull Request, les vérifications sont effectuées localement et fournissent un retour immédiat. Cela réduit significativement les échecs de CI causés par :

- des problèmes de formatage mineurs  
- des noms de tâches manquants  
- des erreurs de syntaxe YAML  

Le cycle de feedback est ainsi considérablement raccourci.


## Plan d'action
### Sécurité
- Ansible Vault: Ajout d'instruction explicite dans le README
- Secret dans les logs: Problème réglé dans cette [merged PR](https://github.com/seapath/ansible/pull/880). Pratique à avoir a l'esprit pour les roles a venir.
- **Problème critique** Injection cron job: A corriger. Le script doit etre ré-écrit proprement ([Details](https://github.com/AntoineDupre/seapath-ansible/wiki/Risque-d'injection-de-commande-dans-%60snmp_getdata.py%60#comment-corriger))

### Q&A
 - linter: 
    - Supprimer les règles de la `skip_list`
    - Desactiver dans les fichiers directement les zones ou certaine regle doivent etre désaciver
    - configurer yamllint avec la regle des 80 charactere
    - corriger avec `ansible-lint -c ansible-lint.config --fix`
Avertissement: Appliquer le linter pour corriger la syntax YAML et les FQCN risque de provoquer beaucoup de conflit avec les PR et branches en cours. Il est recommandé de planifier cette tache et prevenir les contributeur.

 - CI



**Plan d'action:**
- Critique: Script a revoir entièrement

**Plan d'action:**

- Régler dans la PR: https://github.com/seapath/ansible/pull/880
- L'utilisation de `no_log: true` doit etre intégrer pour les roles a venir
- Considérer dans le futur les bonnes pratiques pour protéger les secrets des inventaires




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



Securité:
Ajouter une liste détaillé de ce qui est bien fait et doit perdurer
  What's done well                                                                                                                      

  - No hardcoded passwords or keys committed to the repo                                                                                
  - All sensitive values use variable substitution (e.g., {{ admin_passwd | default(omit) }}, {{ grub_password }}, {{ syslog_tls_key }})
  - Restrictive file permissions on private keys (0600/0640) and secrets (0400)                                                         
  - Runtime secret generation — Ceph keys extracted at runtime via ceph auth get-key, SSH keys generated dynamically                    
  - Random root password generated on boot (debian_hardening)                                                                           
  - .gitignore excludes inventories/*, files/*, and playbooks/* — so user-provided secrets aren't tracked      
