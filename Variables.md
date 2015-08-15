DotVm support few types of variables:
* local
* global
* environment

## Local variables
Local variables are stored within project configuration and are accessible
only in particular configuration file.

### Example
```yaml
vars:
  memory: "1024"

machines:
  - nick: example1
    name: example1
    box: "chef/centos-7.0"
    memory: "%local.memory%"
  - nick: example2
    name: example2
    box: "chef/centos-7.0"
    memory: "%local.memory%"
```

## Global variables
Global variables are configured in `config/globals/*.yaml` files.
You can use these variables in all project configuration files.

### Example
globals/variables.yaml
```yaml
memory: "1024"
```

projects/example.yaml
```yaml
machines:
  - nick: example1
    name: example1
    box: "chef/centos-7.0"
    memory: "%global.memory%"
```

## Environment variables
DotVm passes environment variables into your configuration files.
You can use them by inserting `%env.VARIABLE_NAME%` in your configuration.

### Example
```yaml
machines:
  - nick: example1
    name: example1
    box: "chef/centos-7.0"
    memory: "%env.MEMORY%"
```

```yaml
$ export MEMORY=1024
$ vagrant up example1
```

## Referencing variables
One variable can reference to another one.  

### Example
```yaml
vars:
  root_path: "/home/system"
  www_path: "%local.root_path%/www"
```
