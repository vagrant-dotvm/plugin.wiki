|Vagrant|DotVm|
|-------|:---:|
|boot_timeout|:white_check_mark:|
|box|:white_check_mark:|
|box_check_update|:white_check_mark:|
|box_download_checksum|:x:|
|box_download_checksum_type|:x:|
|box_download_client_cert|:x:|
|box_download_ca_cert|:x:|
|box_download_ca_path|:x:|
|box_download_insecure|:x:|
|box_download_location_trusted|:x:|
|box_url|:x:|
|box_version|:white_check_mark:|
|communicator|:x:|
|graceful_halt_timeout|:white_check_mark:|
|guest|:x:|
|hostname|:white_check_mark: under `name` option|
|post_up_message||
|usable_port_range|:x:|

Example:
```yaml
machines:
  - nick: machine1
    name: machine1.example.com
    box: chef/centos-7.0
    memory: 1024
    cpus: 1
    cpucap: 100
    primary: true
    natnet: 192.168.22.0/24
    boot_timeout: 300
    box_check_update: true
    box_version: ">= 0"
    graceful_halt_timeout: 60
    post_up_message: "hello!"
    autostart: true
```

Please refer to [Vagrant documentation](https://docs.vagrantup.com/v2/vagrantfile/machine_settings.html) to see meaning and possible values
of above options.
