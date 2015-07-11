If you have installed plugin `vagrant-group` plugin then you
are able to associate VM to many groups, and then do basic
operations like `up`, `halt`, `provision`, `destroy` on specific group of VMs.

Example:
```yaml
machines:
  - nick: machine1
    groups:
      - webservers
      - main
```

Please refer to `vagrant-group` [readme](https://github.com/krzysztof-magosa/vagrant-group/blob/master/README.md) to see how to use it.
