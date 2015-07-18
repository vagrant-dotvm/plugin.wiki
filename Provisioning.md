## File provision

|Vagrant|DotVm|
|-------|-----|
|source|:white_check_mark:|
|destination|:white_check_mark:|

## Shell provision

|Vagrant|DotVm|
|-------|-----|
|inline|inline|
|path|path|
|args|args|
|binary|**not supported**|
|privileged|privileged|
|upload_path|**not supported**|
|keep_color|**not supported**|
|name|**not supported**|
|powershell_args|**not supported**|

## Puppet provision

|Vagrant|DotVm|
|-------|-----|
|binary_path|**not supported**|
|facter|**not supported**|
|hiera_config_path|**not supported**|
|manifest_file|manifest_file|
|manifests_path|manifests_path|
|module_path|module_path|
|environment|**not supported**|
|environment_path|environment_path|
|options|**not supported**|
|synced_folder_type|**not supported**|
|synced_folder_args|**not supported**|
|temp_dir|**not supported**|
|working_directory|**not supported**|

At the moment `file`, `shell` and `puppet` provisioning are supported.

Example:
```yaml
provision:
  - type: file
    source: "%project.host%/config.ini"
    destination: "~/config.ini"
  - type: shell
    path: "%project.host%/bootstrap.sh"
    args:
      - "%project.guest%"
  - type: shell
    inline: "echo hello world"
  - type: puppet
    manifests_path: "%project.host%"
    manifest_file: "default.pp"
    module_path: "%project.host%/modules"
```
