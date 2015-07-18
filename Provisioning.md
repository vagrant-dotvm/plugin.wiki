## File provision

|Vagrant|DotVm|
|-------|:---:|
|source|:white_check_mark:|
|destination|:white_check_mark:|

## Shell provision

|Vagrant|DotVm|
|-------|:---:|
|inline|:white_check_mark:|
|path|:white_check_mark:|
|args|:white_check_mark:|
|binary|:x:|
|privileged|:white_check_mark:|
|upload_path|:x:|
|keep_color|:x:|
|name|:x:|
|powershell_args|:x:|

## Puppet provision

|Vagrant|DotVm|
|-------|:---:|
|binary_path|:white_check_mark:|
|facter|:x:|
|hiera_config_path|:white_check_mark:|
|manifest_file|:white_check_mark:|
|manifests_path|:white_check_mark:|
|module_path|:white_check_mark:|
|environment|:white_check_mark:|
|environment_path|:white_check_mark:|
|options|:x:|
|synced_folder_type|:x:|
|synced_folder_args|:x:|
|temp_dir|:x:|
|working_directory|:x:|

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
