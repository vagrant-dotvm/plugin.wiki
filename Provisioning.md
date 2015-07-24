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

## Salt provision

|Vagrant|DotVm|
|-------|:---:|
|minion_config|:white_check_mark:|
|run_highstate|:white_check_mark:|
|install_master|:white_check_mark:|
|no_minion|:white_check_mark:|
|install_syndic|:white_check_mark:|
|install_type|:white_check_mark:|
|install_args|:white_check_mark:|
|install_command|:white_check_mark:|
|always_install|:white_check_mark:|
|bootstrap_script|:white_check_mark:|
|bootstrap_options|:white_check_mark:|
|version|:white_check_mark:|
|minion_key|:white_check_mark:|
|minion_id|:white_check_mark:|
|minion_pub|:white_check_mark:|
|grains_config|:white_check_mark:|
|masterless|:white_check_mark:|
|master_config|:white_check_mark:|
|master_key|:white_check_mark:|
|master_pub|:white_check_mark:|
|seed_master|:white_check_mark:|
|run_highstate|:white_check_mark:|
|run_overstate|:white_check_mark:|
|orchestrations|:white_check_mark:|
|colorize|:white_check_mark:|
|log_level|:white_check_mark:|
|pillar|:x:|

## CFEngine provision

|Vagrant|DotVm|
|-------|:---:|
|am_policy_hub|:white_check_mark:|
|extra_agent_args|:white_check_mark:|
|classes|:white_check_mark:|
|deb_repo_file|:white_check_mark:|
|deb_repo_line|:white_check_mark:|
|files_path|:white_check_mark:|
|force_bootstrap|:white_check_mark:|
|install|:white_check_mark:|
|mode|:white_check_mark:|
|policy_server_address|:white_check_mark:|
|repo_gpg_key_url|:white_check_mark:|
|repo_gpg_key_url|:white_check_mark:|
|upload_path|:white_check_mark:|
|yum_repo_file|:white_check_mark:|
|yum_repo_url|:white_check_mark:|
|package_name|:white_check_mark:|

## Ansible provision

|Vagrant|DotVm|
|-------|:---:|
|groups|:white_check_mark:|
|inventory_path|:white_check_mark:|
|playbook|:white_check_mark:|
|extra_vars|:white_check_mark:|
|sudo|:white_check_mark:|
|sudo_user|:white_check_mark:|
|ask_sudo_pass|:white_check_mark:|
|ask_vault_pass|:white_check_mark:|
|vault_password_file|:white_check_mark:|
|limit|:white_check_mark:|
|verbose|:white_check_mark:|
|tags|:white_check_mark:|
|skip_tags|:white_check_mark:|
|start_at_task|:white_check_mark:|
|raw_arguments|:white_check_mark:|
|raw_ssh_args|:white_check_mark:|
|host_key_checking|:white_check_mark:|

At the moment `file`, `shell`, `puppet`, `puppet_server`, `salt`, `cfengine`, `ansible` provisioning are supported.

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
