# ansible-lint

ansible-lint is already setup in the project. It runs through the ci and check that ansible playbooks, roles, inventories, follows [ansible standards](https://docs.ansible.com/projects/lint/)

Some specific checks has been disable. Here is an analyse of the cost and changes to be done to be ansible standards complient.

## Workflow proposal: Using `pre-commit` for Lint enforcement
`pre-commit` is a tool executed before each commit on user computer. It can automatically runs linters (`ansible-lint`, `yamllint`) before code is committed. Instead of discovering issues only after pushing changes or opening a pull request, linter checks are perform on user machine and provide immediate feedback locally. This significantly reduces CI failures caused by minor formatting issues, missing task names, or YAML syntax errors, and shortens the feedback loop.
 
It garantes that all commit respect linter standards.  As a result, pull requests become cleaner and code reviews can focus on logic, architecture, and design rather than formatting corrections.

It also garantes that linter version will be the same between CI and contributors, preventing discrepancies between local environments and CI.

Setup cost: https://docs.ansible.com/projects/lint/configuring/?h=pre#pre-commit-setup
Easy to setup on project repo, simply refer to official `ansible-lint` repository to get standard configuration.


`.pre-commit-config.yaml`
```
---
repos:
  - repo: https://github.com/ansible/ansible-lint
    rev: v26.1.1
    hooks:
      - id: ansible-lint
        # additional_dependencies:
        #   - ansible
```

Main difficulty is that `pre-commit` has to be install on developpers machine to run on local machine before each commit.
```
pip install pre-commit
pre-commit install
```
[Precommit documentation](https://pre-commit.com/)

Keep in mind that:
```
If a rule is not automatically check in your code, it's not your rule.
```





ansible-lint --fix 
fix a lot of syntax issue
### 



Seems like due to legacy issue with ceph-ansible, the ansible version used in seapath has been forced to an old version. This old ansible version as forced some of the lint to be contrain to exclude 


ansible-lint --profile can be used to slowly improve lint, using different profile verification and enforce new files to follow an higher lint standard than the current standard used, without having to fix everything at once.

ansible-lint --

usage of noqa 


```yml

skip_list:
  - yaml                   # yaml syntax warnings
  - unnamed-task           # All tasks should be named
  - role-name              # All role names should match "^[a-z_][a-z0-9_]*$"
  - risky-file-permissions # All file creation must specify permissions
  - fqcn-builtins          # Can't use buildins module without precising the full name with the "ansible.builtin." prefix

warn_list:
  - no-handler             # "when: result.changed" should trigger a handler instead
  - no-changed-when        # Commands should not change things if nothing needs doing
  - no-relative-paths      # Doesn't need a relative path in role

### Why skip these warnings :
#
# - yaml errors are mostly "line >80 chars" and comment formatting. A yaml auto
# formatter could be run on the repository and would correct some problems.
# Reducing the length size requires a lot of reformatting work and isn't a big
# deal for now.
#
# - unnamed-task are all debugging task and thus not so important to name.
#
# - role-name doesn't seem too important to us.
#
# - risky-file-permissions concern a global cyber-security question : Specifying
# permissions on files must be done on the overall SEAPATH project in order to
# be effective. This is a much bigger task.
#
# - no-handler, no-changed-when and no-relative-paths should not be skipped. The
# raised warnings should be corrected as soon as possible for these three rules to
# run on the CI.
#
# load-failure is needed because we use roles in the playbook directory and in
# the roles directory. This should be fixed by using roles globally.
```


## yaml
This rules has been disabled due to 80 character limit.
Instead of disabling all yaml file, it should target specificaly `yaml[line-length]`
```
skip_list:
  - yaml[line-length]
```

`ansible-lint` provides tools to automaticaly correct yaml syntax. Currently, there is no yaml syntax check and we can see some inconsistency:
* use `"` and `'`
* refer to string values without quotes: `mode 0751` -> `mode: "0751"`
* /!\ use keyword `yes/no` instead of `true/false`. This is not compatible with yaml > 1.2. Currently ansible steal deal with both, and convert everything to python `True/False` boolean. Howerver, in some cases, yes/no can be parsed as string, especially when it's from the cli. `true/false` is recommanded (in lowercase, uppercase also can generate strings instead of booleans) to avoid potential issue and keep consistencty

`ansible-lint` provide a way to fix issues automaticaly:
```
ansible-lint -c ansible-lint.conf --fix=yaml 
```

Here is a good exemple where `pre-commit` can be usefull

## unnamed-task 
[Rules for naming](https://docs.ansible.com/projects/lint/rules/name/)
disabled reason: "unnamed-task are all debugging task and thus not so important to name."
Disabling error checking base on current repository status does not seems to be relevant. Even if unamed tasks are only debug tasks, nothing guarantee future changes will not introduce unamed tasks for production related feature.
The linter is suppose to offer this check, and it seems relevent to explicitely disable linter check in yml files than disable this check for the entire repo.


Debug tasks shall be named or explicitely exclude from miss name checking.
`ansible-lint` provides a way to mark task to disable some specific linter checking. Here, `# noqa: name[missing]`

Following line shall fix it:
```bash
find . -type f \( -name "*.yml" -o -name "*.yaml" \) -exec sed -i -E 's/^([[:space:]]*- debug:)$/\1  # noqa: name[missing]/' {} +
```


Howerver, it appears that there in the project other case where tasks are missing name:
### `include_tasks`
It's recommended to give a name to `include_tasks`, it brings:
- better clue on include failures
- improve roles and playbook generated documentation
- better readability in expansible and CI outputs.

`include_tasks` has to been seen of a high level task. As we give in playbook a name when calling a role, it's better to also give a name when calling a sub tasks.

can be fixed by adding generic name like: `name: Include mytask.yml`
```bash
find . -type f \( -name "*.yml" -o -name "*.yaml" \) -exec perl -i -pe '
  if (/^(\s*)-\s*include_tasks:\s*(.+?)(\s*(#.*)?)\s*$/) {
    my ($ind, $task, $trail) = ($1, $2, $3 // "");
    $task  =~ s/\s+$//;          # trim fin
    $trail =~ s/\s+$//;          # trim fin 
    $_ = "${ind}- name: Include $task\n${ind}  include_tasks: $task$trail\n";
  }
' {} +

```
### Condition test name
Consider the following configuration:
```yml
  - when: network_sriovpool_pool_defined.rc != 0
  block:
    - name: Copy libvirt xml SRIOV network pool file
      template:
          src: sriov_network_pool.xml.j2
          dest: /tmp/sriov_network_pool.xml
```
This is an example of a nested Ansible structure from the code base. Some actions need to be performed only when specific conditions or configurations are defined.

According to Ansible best practices, every task must have a name. Task names clearly describe what is being configured, make playbook execution easier to understand, and produce meaningful output logs. It is not enough to simply perform a conditional test, the task must also be named so that the execution output explicitly reflects what Ansible is doing.

Clear task names are especially important when tasks are skipped due to inventory configuration or when a condition triggers a block of configuration tasks. When a task is conditional, its name should explicitly describe the intended state. It is recommended to use verbs such as:
* `Ensure`
* `Verify`
* `Create`
* `Install`
* `Configure`
* `is present`
* `is defined`
* `exists`

For example:


```
Ensure that Hubert Farnsworth is alive and shock him if health check is defined
```
Clear and descriptive task names ensure that the output accurately reflects when a condition has triggered a set of subtasks, avoids confusing logs, and makes it obvious what has been skipped and why.

No name outputs:
```
TASK [????] *****************************************
TASK [Copy libvirt xml SRIOV network pool file]******
```
```
TASK [????] *****************************************
skipping: [myhost]
```

Correctly named outputs
```
TASK TASK [Ensure SRIOV network pool exists]  *******
TASK [Copy libvirt xml SRIOV network pool file]******
```
```
TASK [Ensure SRIOV network pool exists] *******************
skipping: [myhost]
```


#### Fix it
No magical solution, need to manualy add relevent names.


[playbooks/seapath_setup_network.yaml](https://github.com/seapath/ansible/blob/5ddd881eef7df4e3f72b068c3fcaf8de0cdc37b3/playbooks/seapath_setup_network.yaml#L88)


### import role
playbooks/replace_machine_shrink_mon.yaml

* [playbooks/replace_machine_shrink_mon.yaml](https://github.com/seapath/ansible/blob/5ddd881eef7df4e3f72b068c3fcaf8de0cdc37b3/playbooks/replace_machine_shrink_mon.yaml#L67)
* [playbooks/replace_machine_shrink_mon.yaml](https://github.com/seapath/ansible/blob/5ddd881eef7df4e3f72b068c3fcaf8de0cdc37b3/playbooks/replace_machine_shrink_mon.yaml#L70)
* [playbooks/replace_machine_shrink_osd.yaml](https://github.com/seapath/ansible/blob/5ddd881eef7df4e3f72b068c3fcaf8de0cdc37b3/playbooks/replace_machine_shrink_osd.yaml#L60)
* [playbooks/replace_machine_shrink_osd.yaml](https://github.com/seapath/ansible/blob/5ddd881eef7df4e3f72b068c3fcaf8de0cdc37b3/playbooks/replace_machine_shrink_osd.yaml#L63)
* [text](url)
* [text](url)


### include_vars
[playbooks/test_run_cukinia.yaml](https://github.com/seapath/ansible/blob/5ddd881eef7df4e3f72b068c3fcaf8de0cdc37b3/playbooks/test_run_cukinia.yaml#L16)



## file permissions
utilisation de `umask` par defaut. Difficile.

47 risky-file-permissions profile:safety tags:unpredictability

## Acces dictionnary value using key as attribute
```
  example {{ groups.cluster_machines[0] }}
```

groups is a dictionnay, and jinja allows to acces values as attribute.
Jinja tries to acces data in this order:

1) getattr(groups, "cluster_machines")
2) groups["cluster_machines"]

So, technicaly, even if cluster_machines is not an attribute, jinja allows to acces it as an attibute. This is usually usefull when doing html templates and use dictionnaries as object with attribbutes.

The issue is that this approche can get side effect, and genere issues. It can creates collisions between real attributes, and element keys if they have the same name. 
A simple exemple is to have an element in our dictionnary name `keys`, which collide with the dictionnary method `dict.keys()`
Another exemple is to get names like `cluster machine`, or `cluster-machine`.
Error message can be quiet hard to understand in this cases, due to side effect errors.


We don't allways have this in mind and jinja can be a bit permissive here, and we shall keep in mind to follow the zen of python.

Also, it appears that most of the time in seaptath ansible, dictionnary values are correctly access, and the attribute way shall be replace to keep consistency.

## Ansible Galaxy namespace
in order to link roles and their requirement, it's recommand to define in role's meta data a common namespace. 
By default if namespace is not set, ansible galaxy will use author name. 
Author names does not always follow namepace naming convention, using for exemple capital letter. Currently the project name space is `Seapath` and shall be properly set to `seapath`.

Think of what can be moved and useful outside seapath 
for exemple ceph seems to be stongly linked to seapath, see if it has sense to rename variable to be generic, like distribution, or if it depend on seapath architecture like clusters
OS configuration (debian, centos) have to stay here, specific to seapath
CI configuration shall be moved.


currently, roles are directly called from the repo playbook, whitout refering to a namespace. 
README files refers as playbook exemple to a namespace `seapath_ansible` for roles that does not exist in the project.


## idempotency

complicated. 

Move script to ansible roles

Assure to use ansible a state description more than a collection of tasks.
Exemple: [network_basics](https://github.com/seapath/ansible/blob/main/roles/network_basics/tasks/main.yml)
Even if it uses only ansible primitive, it's build like `wipe repo -> deploy file`

Idempotency means that if a job is applied twice, the second try is suppose to do nothing. Here, the repo will be wipe again because it already contains the file that we want to deploy.
correct approche shall be `ensure that only our config file is deploy`

## ansible galaxy colleciton
avangage: ci simpler and faster if split

## 



## role structure:
some copy paste can be avoided with roles dependancies
for instance:
Configure syslog-ng TLS client certificates if needed
is copy/paste in different os setup. (centos, oracle linux, debian)
edit pacemaker service.
shall get their own role.







plan:
molecule > refactor unit > idempotency.





gererer les dépendances: 

dependencies:
  - role: seapath.libvirt_client

lorsque un role dépend d'un autre.





fetch/flat:
https://github.com/seapath/ansible/pull/876



no script approach, state approach, role explicit
https://github.com/seapath/seapath-ansible/blob/main/roles/backup_restore/tasks/main.yml#L10
has to be a task, to be sure it's applied well.





) Mettre des tags partout

Ex :

tags: [vim], [logging], [accounts], [grub], [network]
Ça permet de faire --tags logging ou --skip-tags network.




create.yml is to build images



testinfra with pytest: https://medium.com/@george.shuklin/testinfra-pytest-delights-3e0a7d5c84d2






add test for scipt or tools that are deployed here 




 failed_when: false
changed_when: true




Smoke test	Vérifier que le système démarre et répond
Test fonctionnel	Vérifier que les fonctionnalités marchent
Test unitaire	Vérifier une petite unité de logique
Test d’intégration	Vérifier interactions entre composants

playbooks/
 ├─ site.yml
 └─ smoke-test.yml

ansible molecule bien meilleurs que smoke test.


peux avoir un molecule global si besoin, sinon des smokes tests.
peux tester les playooks depuis molecule.







  ┌───────────────────────────────────────────────────┬─────────────────────────┬──────────────┐
  │                       File                        │          Line           │ What to add  │
  ├───────────────────────────────────────────────────┼─────────────────────────┼──────────────┤
  │ roles/configure_libvirt_rdb_secret/tasks/main.yml │ 41 (Get Ceph key)       │ no_log: true │
  ├───────────────────────────────────────────────────┼─────────────────────────┼──────────────┤
  │ roles/configure_libvirt_rdb_secret/tasks/main.yml │ 64 (Set key in libvirt) │ no_log: true │
  ├───────────────────────────────────────────────────┼─────────────────────────┼──────────────┤
  │ roles/debian/tasks/main.yml                       │ 110 (Adding admin user) │ no_log: true │
  ├───────────────────────────────────────────────────┼─────────────────────────┼──────────────┤
  │ roles/centos/tasks/main.yml                       │ 83 (Adding admin user)  │ no_log: true │
  ├───────────────────────────────────────────────────┼─────────────────────────┼──────────────┤
  │ roles/oraclelinux/tasks/main.yml                  │ 117 (Adding admin user) │ no_log: true │
  └───────────────────────────────────────────────────┴─────────────────────────┴──────────────┘