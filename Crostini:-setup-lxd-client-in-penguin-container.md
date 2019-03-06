#### source: [kgersen/setup-lxd for crostini.txt](https://gist.github.com/kgersen/133ebfef23ce1df024fb066af6ad0126)

------
Prerequisites assumed -
1. Sign-in to Chromebook
2. Enable 'Linux (Beta)' in Settings

------
##### Get into a crosh session and get things going
- press <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>t</kbd>
- `vsh termina` (or `vmc start termina` if it's not running)
- `lxc start penguin` (if it's not running)

##### enable LXD to listen to the network and setup a trust password
- `lxc config set core.https_address :8443`
- `lxc config set core.trust_password [some-password]`

##### create an Ubuntu container
- `lxc launch ubuntu:18.04 c1`
##### copy the lxc command from it
- `lxc file pull c1/usr/bin/lxc /tmp/lxc`
##### copy it to penguin
- `lxc file push /tmp/lxc penguin/usr/local/bin/`
- `rm /tmp/lxc`
- `lxc delete c1` (if you don't want it any longer)

##### note the host ip ([HOSTIP] here after) in the ipv4.address line
- `lxc network show lxdbr0` 

##### open termina

- `lxc remote add chromeos [HOSTIP]`
(use the password [some-password] used for lxc config...)
- `lxc remote set default chromeos`

##### all done.

##### test if it works:
- `lxc list`
