`options` dictionary in config gives you ability to set global options for:
* ssh
* winrm
* vagrant

```yaml
options:
  ssh:
    - name: forward_x11
      value: true

  winrm:
    - name: username
      value: vagrant

  vagrant:
    - name: host
      value: linux

machines:
  - nick: machine1
    name: machine1.example.com
    box: chef/centos-7.0
    memory: 1024
    cpus: 1
    cpucap: 100
```
