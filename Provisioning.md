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
