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



### Excecution de commande dans des scripts.





Q&A



Amelioration

