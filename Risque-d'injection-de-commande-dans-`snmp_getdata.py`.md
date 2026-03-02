See issue: https://github.com/seapath/ansible/issues/833#issuecomment-3973115984
## Fichier

`roles/snmp/files/snmp_getdata.py`

Ce script s'execute toutes les 5 minutes via cron (`/etc/cron.d/seapathsnmp`) en tant que **root**. Il collecte des donnees de sante systeme (SMART, Ceph, RAID, LVM, etc.) et les expose via SNMP.

## Probleme

### 1. `shell=True` dans `run_command()`

Le probleme principal se situe dans la command :

```python
def run_command(command):
    result = subprocess.check_output(command, shell=True, executable='/bin/bash').decode()
    return (result)
```

`shell=True` indique a Python de passer la chaine de commande entiere a `/bin/bash -c "..."`. Bash interprete alors les caracteres speciaux (`$`, `;`, `|`, `&&`, backticks, etc.). Si une variable est un jour interpolee dans une chaine de commande depuis une source externe (fichier de configuration, variable SNMP, nom d'hote, label de disque...), un attaquant pourrait injecter des commandes arbitraires.

### 2. Patterns risques dans le code actuel

Bien que le code actuel utilise principalement des commandes codees en dur, plusieurs patterns sont fragiles :

**Iteration sur les noms de disques :**

```python
for disk in ["sda","sdb","sdc","sdd"]:
    command = f""" /usr/sbin/smartctl -H /dev/{disk} | ... """
```

Actuellement code en dur, mais si cela etait modifie pour decouvrir les disques dynamiquement, un peripherique nommé malicieusement pourrait injecter des commandes.

**Variables non quotees dans le bash embarque :**

```bash
/usr/bin/virsh --connect qemu:///system list --name | sed -s "/^$/d" | while read i
do
    echo Domain: \'$i\'
    /usr/bin/virsh --connect qemu:///system dommemstat --domain $i
done
```

`$i` n'est pas quote. Un nom de VM contenant des metacaracteres shell serait interprete par bash.

**Scripts bash multi-lignes embarques dans Python  :**

Des scripts shell entiers sont ecrits comme des f-strings Python et passes a `shell=True`. Ils sont difficiles a auditer et a maintenir.

### 3. Pas de gestion d'erreur

`subprocess.check_output()` produit une `CalledProcessError` sur tout code de retour non nul. Il n'y a aucun `try/except` dans le script. Une seule commande en echec (disque retire, service arrete) fait planter l'ensemble du job cron et **toutes les donnees SNMP cessent d'etre collectees**.

## Comment corriger

### Utiliser `shell=False` pour les commandes simples

Pour les commandes qui n'ont pas besoin de pipes ou de fonctionnalites shell, passer une liste :

```python
def run_command_safe(command_list):
    try:
        result = subprocess.run(
            command_list,
            capture_output=True,
            text=True,
            check=False,
            timeout=30,
        )
        return result.stdout
    except (subprocess.TimeoutExpired, OSError):
        return ""

data = run_command_safe([ipmitool, "sensor", "-v"])
```

### Remplacer les commandes pipees par de la logique Python

De nombreux pipelines `| grep | awk | sed` peuvent etre remplaces par des operations directement en python plutot que d'invoquer des commandes dans un shell.

### Extraire le bash embarque dans des scripts separes

Les scripts bash multi-lignes  devraient etre deplacer dans des scripts shell independants  :

```python
# AVANT — 25 lignes de bash embarquees dans une f-string Python
command = f"""
FILE=/tmp/dommemstat.txt
function create_or_rewrite {{
  /usr/bin/virsh --connect qemu:///system list --name | sed -s "/^$/d" | while read i
  do
    echo Domain: \'$i\'
    /usr/bin/virsh --connect qemu:///system dommemstat --domain $i
  done > $FILE
}}
...
"""

# APRES — creer roles/snmp/files/scripts/snmp_dommemstat.sh
data = run_command_safe(["/usr/local/bin/snmp_dommemstat.sh"])
```

### Ajouter la gestion d'erreur

Encapsuler tous les appels pour empecher qu'un seul echec ne fasse planter l'ensemble de la collecte de donnees :

```python
def run_command_safe(command_list):
    try:
        result = subprocess.run(
            command_list,
            capture_output=True,
            text=True,
            check=False,
            timeout=30,
        )
        return result.stdout
    except (subprocess.TimeoutExpired, OSError):
        ...
```
### Exécuter le cron job avec un utilisateur dédié.
Le job ansible devrait déployé un utilisateur dédié pour exécuter ce cron job, afin qu'il ne s'exécute pas en tant que root, et bien délimiter ce que le cron job peut faire.


### Test unitaire:
Des tests unitaires python devrait etre ajouter pour s'assurer des comportements souhaiter d'un tel script, et garantir la bonne gestion des erreurs.

