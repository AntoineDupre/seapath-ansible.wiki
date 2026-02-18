# ansible-lint

Seems like due to legacy issue with ceph-ansible, the ansible version used in seapath has been forced to an old version. This old ansible version as forced some of the lint to be contrain to exclude 


ansible-lint --profile can be used to slowly improve lint, using different profile verification and enforce new files to follow an higher lint standard than the current standard used, without having to fix everything at once.

ansible-lint --

usage of noqa 


## unnamed-task 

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
    $trail =~ s/\s+$//;          # trim fin (commentaire éventuel)
    $_ = "${ind}- name: Include $task\n${ind}  include_tasks: $task$trail\n";
  }
' {} +

```
### Condition test name
Consider the following configuraiton:
```
  - when: network_sriovpool_pool_defined.rc != 0
  block:
    - name: Copy libvirt xml SRIOV network pool file
      template:
          src: sriov_network_pool.xml.j2
          dest: /tmp/sriov_network_pool.xml
```
Test condition Tasks has to be named, even if they contained named sub tasks. Otherwise they appear like
```
TASK [????] *****************************************
TASK [Copy libvirt xml SRIOV network pool file]******
```
It's important to give a name to this conditional task, to create clear blocs in ansible outputs, especially if the condition in not satiffied, an output will be clearly dispay that this part of the configuration as been skipped.
```
TASK [Ensure SRIOV network pool exists] *******************
skipping: [myhost]
```
Those tasks can be named explicitely to represent trigger condition like: 
```
Ensure that Hubert Farnsworth is alive and shock him if health check is defined
```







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

currently, roles are directly called from the repo playbook, whitout refering to a namespace. 
README files refers as playbook exemple to a namespace `seapath_ansible` for roles that does not exist in the project.


## idempotency