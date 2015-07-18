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
|binary|:white_check_mark:|
|privileged|:white_check_mark:|
|upload_path|:white_check_mark:|
|keep_color|:white_check_mark:|
|name|:white_check_mark:|
|powershell_args|:white_check_mark:|

## Puppet apply provision

|Vagrant|DotVm|
|-------|:---:|
|binary_path|:white_check_mark:|
|facter|:white_check_mark:|
|hiera_config_path|:white_check_mark:|
|manifest_file|:white_check_mark:|
|manifests_path|:white_check_mark:|
|module_path|:white_check_mark:|
|environment|:white_check_mark:|
|environment_path|:white_check_mark:|
|options|:white_check_mark:|
|synced_folder_type|:white_check_mark:|
|synced_folder_args|:white_check_mark:|
|temp_dir|:white_check_mark:|
|working_directory|:white_check_mark:|

## Puppet server provision

|Vagrant|DotVm|
|-------|:---:|
|client_cert_path|:white_check_mark:|
|client_private_key_path|:white_check_mark:|
|facter|:white_check_mark:|
|options|:white_check_mark:|
|puppet_node|:white_check_mark:|
|puppet_server|:white_check_mark:|

At the moment `file`, `shell`, `puppet` and `puppet_server` provisioning are supported.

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
