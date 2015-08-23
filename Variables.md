DotVm supports variables in configuration files.
You can declare global-wide and project-wide variables.
DotVm gives you also access to environment variables
and to virtual environments related to DotVm project.

## Global variables
Global variables are configured in `variables/*.yaml` files.
You can use these variables in configuration files within all projects.

### Example
globals/variables.yaml
```yaml
memory: "1024"
```

projects/example/machines/example.yaml
```yaml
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
- nick: example1
  name: example1
  box: "chef/centos-7.0"
  memory: "%env.MEMORY%"
```

```yaml
$ export MEMORY=1024
$ vagrant up example1
```

## Virtual DotVm variables
DotVm generates some variables to make your life easier:
* host.project_dir
* host.files_dir
* guest.project_dir
* guest.files_dir

