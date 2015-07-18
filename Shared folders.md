|Vagrant|DotVm|
|-------|:---:|
|create|:white_check_mark:|
|disabled|:white_check_mark:|
|group|:x:|
|mount_options|:x:|
|owner|:x:|
|type|:white_check_mark:|
|nfs_export|:x:|
|nfs_udp|:x:|
|nfs_version|:x:|
|rsync__args|:x:|
|rsync__auto|:x:|
|rsync__chown|:x:|
|rsync__exclude|:x:|
|rsync__rsync_path|:x:|
|rsync__verbose|:x:|
|smb_host|:x:|
|smb_password|:x:|
|smb_username|:x:|

Host location of shared folder should be specified using `host` key,
guest location by using `guest` key.

Example:
```yaml
machines:
  - nick: main
    shared_folders:
      - host: ~/projects
        guest: /srv/www
        disabled: false
        create: false
        type: null
```
