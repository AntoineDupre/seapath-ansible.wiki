### Taches

**[Q&A]**
- [1] [Amélioration CI](###Amélioration-CI): Creation de stage (Q&A / Molecule Test / Functionnal Test / Report) 
- [1] Améliotation linter: Activer les règles Manquantes et désactiver explicitement dans le code avec #noqa
- [1] Pre commit: Outils permettant de s'affranchir des problemes de Q&A dans les commits.

**[Refactoring basic]**
- [1] anti patern: Supprimer l'utilisation 
- [2] tache monolitique: Décomposer un maximum les taches fichiers en sous taches.
- [3] duplication: Restructurer les roles autours 

**[Sécurité]**
- [0] faire attention au log
- [1] sensibiliser a l'utilisation de Ansible Vault
- [3] faire attention au script
- [3] limiter les privileges des services

**[Production Friendly]**
- [3] documentation des varibable: default dans les roles
- [2] déplacer les roles de ci dans un repo externe
- [1] Inventaire -> exemple
- [5] change when
- [5] refactor action vers etats
- [8] idempotecy et --check
- [2] utilisation de tag

**[Test unitaire]**
- [3] test script
- [8] test roles
- [8] test playbook


### Approche envisagée


L’application de ces recommandations constitue un processus progressif à l’échelle du projet. Les rôles étant relativement indépendants, une stratégie itérative est recommandée.

Cette approche vise à mettre en place les bonnes pratiques décrites ci-dessous en priorité pour :
 - Les rôles critiques (à identifier)
 - Les nouveaux rôles
 - Les rôles faisant l’objet d’un besoin de refactoring (voir liste)

Recommandations lors de l’écriture ou du refactoring d’un rôle:

 - Limiter le périmètre des rôles
 - Organiser les tâches dans plusieurs fichiers (`tasks/main.yml`, `tasks/install.yml`, `tasks/config.yml`, etc.) 
 - Éviter l’utilisation directe de `shell` et `command`
 - Utiliser correctement `changed_when` et `failed_when` afin de: 
    - Garantir une sortie cohérente
    - Éviter les faux positifs
    - Respecter les principes d’idempotence
 - Décrire un état et non une action
 - Ajouter des contrôles d’état lors de l’usage de commandes non natives (exemple `rsync` qui définie les mode d'un fichier)
 - Garantir l’idempotence
 - Ajouter des tests Molecule dans une approche proche du test unitaire. (Si il est difficile d'écrire des tests unitaires, c'est généralement que la structure est mauvaise)
 - Protéger les secrets
   - `no_log: True` pour eviter les fuites de secret dans les log
   - Ansible Vault pour protéger les secrets dans les inventaires
 - Documenter les variables du rôle: 
   - Définir ses variables dans defaults/main.yml
   - Fournir des valeurs par défaut cohérentes


***



Description Taches:
### Amélioration CI
Voir proposal: https://github.com/seapath/ansible/pull/886

L'idée est d'alléger les tests fonctionnelles de tous les tests qui sont propre au repo ansible. Les machines qui exécutes les tests fonctionnelles sont des ressources limités, et il est préférable de ne pas les surcharger ou les polluer avec des tests qui peuvent etre exécutés dans des environnement plus standard.

La PR propose de séparer les tests Q&A, mais l'idée générale est également d'ajouter une étape de tests unitaires avec molécules (qui ne nécessite pas de machine physique dédié).
 


 Creation de stage (Q&A / Molecule Test / Functionnal Test / Report) 
- [1] Améliotation linter: Activer les règles Manquantes et désactiver explicitement dans le code avec #noqa
- [1] Pre commit: Outils permettant de s'affranchir des problemes de Q&A dans les commits.

**[Refactoring basic]**
- [1] anti patern: Supprimer l'utilisation 
- [2] tache monolitique: Décomposer un maximum les taches fichiers en sous taches.
- [3] duplication: Restructurer les roles autours 

**[Sécurité]**
- [0] faire attention au log
- [1] sensibiliser a l'utilisation de Ansible Vault
- [3] faire attention au script
- [3] limiter les privileges des services

**[Production Friendly]**
- [3] documentation des varibable: default dans les roles
- [2] déplacer les roles de ci dans un repo externe
- [1] Inventaire -> exemple
- [5] change when
- [5] refactor action vers etats
- [8] idempotecy et --check
- [2] utilisation de tag

**[Test unitaire]**
- [3] test script
- [8] test roles
- [8] test playbook

