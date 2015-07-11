Most of `Vagrant` VM options are available in DotVM.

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
