## ansible-lint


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
`include_tasks`


does not seems to be a good reason to disable it for the entire project.
Currently it means that for all new developpement, nothing check that task are named. The fact that all the unamed task are debug tasks does not seems a good reason to disable this check for the entire project
it's recommand to activate this check and either fix errors in debug task, or explicitely disable check with noqa flag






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