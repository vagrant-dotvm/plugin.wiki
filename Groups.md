If you have installed plugin `vagrant-group` plugin then you
are able to associate VM to many groups, and then do basic
operations like `up`, `halt`, `provision`, `destroy` on specific group of VMs.

### Example
```yaml
machines:
  - nick: machine1
    groups:
      - webservers
      - main
```

### Related documentation
* https://github.com/krzysztof-magosa/vagrant-group/blob/master/README.md
