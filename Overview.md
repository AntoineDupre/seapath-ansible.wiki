### Taches

**[Q&A]**

| Points | Taches | Description |
| ------ | ------ | ----------- |
| [1] | [Amélioration CI](#Amélioration-CI) | Creation de stage dans le CI (Q&A / Molecule Test / Functionnal Test / Report) 
| [1] | [Améliotation linter](#Améliotation-linter) | Activer les règles manquantes de `ansible-lint` et `yamllint` |
| [1] | [Pre commit](#Pre-commit) | Ajout d'outil permettant de s'affranchir des problemes de Q&A dans les commits. |


**[Refactoring basic]**
| Points | Taches | Description |
| ------ | ------ | ----------- |
| [1] | [Anti-patern](#anti-patern) | Supprimer les patterns qui vont à l'encontre de la philosophie de ansible. |
| [2] | [Tâche monolitique](#tache-monolitique) |  Décomposer un maximum les fichiers trop complexe en sous fichiers qui regroupent des éléments indépendants. |
| [3] | [Code dupliqué](Duplication) |  Restructurer les roles pour eviter la duplication de code. Ceci concerne principalement les roles d'installation des distributions qui sont globalement identique. |

**[Sécurité]**
| Points | Taches | Description |
| ------ | ------ | ----------- |
| [0] | [Secret proteger](#Secret-protégé) | S'assurer que les secrets n'apparaissent pas dans le log produit par ansible. Utilisation de `no_log: True` |
| [1] | [Ansible Vault](#Ansible-Vault): | Le projet ne comporte pas de secret, mais il est important de sensibiliser les utilisateurs et les rédacteur de playbook aux enjeux de protéger les mots de passes et secret via AnsibleVault |
| [3] | [Porter des scripts](#Audit-Script) | Auditer les scripts déployés par ansible. Le projet contient des scripts qui sont souvent cachés dans la structure d'un role. Les scripts ainsi déployé doivent resté minimaliste et ne pas introduire de logique trop complexe (voir email sécurité snmp sur mailing list seapath|
| [3] | [Utilisateur par service](#Utilisateur-par-service) | S'assurer que les services déployés, particulièrement ceux qui exécute des scripts ou de la logique customisée, s'execute avec des permissions limitées et un utilisateur dédié |

**[Production Friendly]**
| Points | Taches | Description |
| ------ | ------ | ----------- |
| [3] | [Documentation des varibables](#Documentation-des-varibables) | Ajouter `default/main.yml` dans tous les roles ansible afin de facilement documenter les variables, exposer l'interface de configuration officielle du role, et données des valeurs par défaut |
| [2] | [Role de ci](#role-de-ci) | Déplacer les roles qui ne sont pas en lien avec la configuration de seapath (les roles propres à la configuration du CI) dans un repo annexe. |
| [1] | [Inventaire](#Inventaire) | Déplacer les inventaires d'exemple dans un dossier `exemple_inventaire` afin de ne pas mélanger les exemples avec les potentielles inventaires ou configurations officielles ou de productions. |
| [5] | [change when](#change-when) | Revoir l'implémentation du pattern `change_when` et s'assurer qu'il correspondent a une logique conditionnelle valide. Il est important que les changements soit correctement reporter a ansible afin de permettre l'utilisation de `--check` en production, afin de vérifier l'état de la configuration | 
| [5] | [Action vers Etats](#action-vers-etat) | Revoir la structure des roles afin d'eviter que les roles ressembles a une série d'action a effectuer. Un role est une description d'état a atteindre sur la machine. L'utilisation de `shell` ou de `commande` doit donc être utiliser avec minutie. |
| [8] | [Idempotency](#idempotency) | S'assurer que les taches puissent être appliqué deux fois de suite, sans que la deuxieme applications produise de changement. |
| [2] | [Tags](#tags) |  utilisation de tag | Les taches dans des roles peuvent doivent contenir des tags, afin de les identifier. Le minimum est de mettre un tag correspondant au role a toute les taches d'un même role |

**[Test unitaire]**
| Points | Taches | Description |
| ------ | ------ | ----------- |
| [3] | [Test script](#test-script) | Les scripts complexes doivent avoir des tests unitaires afin de garantir leurs logiques.  | 
| [8] | [Test roles](#test-roles) | Les tests actuelles sont des tests fonctionnelles, des tests unitaires indépendant devrait etre ajouté.| 
| [8] | [Test playbook](#test-playbook) | Les playbooks doivent avoir des tests. Les playbooks correspond à l'interface offerte aux utilisateurs, ils doivent etre fiable et testé.| 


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

La PR propose de séparer les tests Q&A, mais l'idée générale est également d'ajouter une étape de tests unitaires avec molécules (qui ne nécessite pas de machine physique dédiée).
 

***

### Améliotation linter
***
### Pre commit
***
### anti patern
***
### tache monolitique
***
### duplication
***
### Secret protégé
***
### Ansible Vault
***
### Audit Script
***
### Utilisateur par service
***
### documentation des varibables
***
### roles de ci
***
### Inventaire 
***
### change when
***
### Action vers Etat
***
### Idempotecy
***
### Tags
***
### test script
***
### test roles
***
### test playbook
***