# How to install DotVm
In order to install `DotVm` you need to use plugin mechanism which is builtin into Vagrant.

```
$ vagrant plugin install vagrant-dotvm
Installing the 'vagrant-dotvm' plugin. This can take a few minutes...
Installed the plugin 'vagrant-dotvm (0.14.0)'!
```

It is recommended, especially for larger configurations, to install also `vagrant-group` plugin.

```
$ vagrant plugin install vagrant-group
Installing the 'vagrant-group' plugin. This can take a few minutes...
Installed the plugin 'vagrant-group (0.2.0)'!
```

# How to create Vagrantfile
Now you can create your first configuration.
Let's begin with Vagrantfile:

```ruby
require 'vagrant-dotvm'

Vagrant.configure(2) do |config|
  config_path = File.dirname(File.expand_path(__FILE__)) + "/config"
  dotvm = VagrantPlugins::Dotvm::Dotvm.new config_path
  dotvm.inject(config)
end
```

As you can see in 4th line configuration directory will be expected in the same directory
where your `Vagrantfile` sits. You can change `config_path` to store configuration in different,
hardcoded directory.

```ruby
require 'vagrant-dotvm'

Vagrant.configure(2) do |config|
  config_path = File.expand_path("~/.dotvm/config")
  dotvm = VagrantPlugins::Dotvm::Dotvm.new config_path
  dotvm.inject(config)
end
```

In above example configuration directory will be expected in `.dotvm/config` under your `$HOME` diretory.

# Configuration directory structure
Now you need to create directory configured within your `Vagrantfile`.
Under configuration directory you need to create directory `projects` where you will store
your projects. Each project has its own directory there where you will store all files related to this
specific project.

Example structure conaining two projects, each one has 3 separate files for each role of VMs.
```text
.
├── Vagrantfile
└── config
    └── projects
        ├── project-a
        │   ├── caches.yaml
        │   ├── databases.yaml
        │   └── webservers.yaml
        └── project-b
            ├── caches.yaml
            ├── databases.yaml
            └── webservers.yaml
```
