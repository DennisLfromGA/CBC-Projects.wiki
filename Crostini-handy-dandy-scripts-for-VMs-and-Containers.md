#### If you like you can check out some scripts I wrote for termina and containers.
**Disclaimer:** *These scripts mainly just provides some aliases for the full commands so it may not be beneficial to many.*

> scripts source are in: [scripts](https://github.com/DennisLfromGA/CBC-Projects/tree/crostini/scripts)

*Here's how to do it ...* 
( And like @Jim says: _Please read **all** the words ..._ ;-)

----
## Part 1 (for VMs) - In your Termina shell session -
    
#### 1. Sign-in to your account then open a crosh session using:

  <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>t</kbd>

#### 2. Get into your Termina shell named *'dev'* or whatever you named it:

  `vmc start dev` 

\- or if it's already started -
 
  `vsh dev`

Then change directories to the '`/mnt/stateful/lxd_conf`' folder:

  `cd $LXD_CONF`

#### 3. Then enter this: 

  `curl -L http://bit.ly/2qOm9FR -o lxd-conf.bin.tar.gz`

That will download the tar gzip file to '`/mnt/stateful/lxd_conf`'
    
#### 4. Then enter this to extract it and place it in `/mnt/stateful/lxd_conf/bin`: 

  `gzip -d   lxd-conf.bin.tar.gz`   
  `tar -xvaf lxd-conf.bin.tar.gz -C $LXD_CONF`

Here's a list of the files you should now have in '`/mnt/stateful/lxd_conf/bin/`'
```    
ls -la bin/
total 352K
drwxr-xr-x. 2 chronos chronos        4.0K Apr 25 00:12 .
drwx--x---. 8 chronos chronos-access  12K Apr 25 10:00 ..
-rw-r--r--. 1 chronos chronos        3.7K Apr 24 23:29 .bash_aliases
-rw-r--r--. 1 chronos chronos         388 Apr 24 23:29 .bash_profile
-rw-r--r--. 1 chronos chronos        3.2K Apr 24 23:29 .bashrc
-rw-r--r--. 1 chronos chronos        2.5K Apr 24 23:29 .lxc.bash_aliases
-rw-r--r--. 1 chronos chronos        2.9K Apr 24 23:29 lxc.bashrc
-rw-r--r--. 1 chronos chronos         841 Apr 24 23:29 .lxc.termina_aliases
-rwxr-xr-x. 1 chronos chronos         655 Apr 24 23:29 mywanip
-rwxr-xr-x. 1 chronos chronos         20K Apr 24 23:29 name
-rw-r--r--. 1 chronos chronos        1.1K Apr 24 23:29 .profile
-rwxr-xr-x. 1 chronos chronos        226K Apr 24 23:29 screenfetch
-rwxr-xr-x. 1 chronos chronos        2.4K Apr 24 23:29 transfer.sh
```
 
#### 5. Now in your Termina session run this:

  `source $LXD_CONF/bin/lxc.bashrc`

That will setup your environment and give you some aliases & stuff to make things a little easier.
To see what aliases are defined just run:

  `al`
        
You can see shortcuts for a lot of often used commands, if you forget or want to look for those with 'lxc' for example just run this:

  `alf lxc`
        
**Important:** *Each time you start your Termina session you will need to run __Step 5__ again.*
   
   
----
## Part 2 (for Containers) - In your Linux container shell, like stretch, etc. -
    
#### 1. Get into your Linux container shell like *'stretch'* or whatever you named it:

  `run_container.sh --container_name=stretch --shell --user=<username>`
    
Substitute the *container_name* and *\<username\>* to match your situation.

#### 2. Then make sure you're in your `$HOME` directory
    
  `cd`
    
#### 3. Then enter this: 

  `sudo apt-get install curl wget`   

  `curl -L http://bit.ly/2qOm9FR -o lxd-conf.bin.tar.gz`   

\- or if 'curl' can't be found -   

  `wget -q http://bit.ly/2qOm9FR -O lxd-conf.bin.tar.gz`   

That will download the tar gzip file to your `$HOME` folder.
    
#### 4. Then enter this to extract it and place it in '`~/bin`': 

  `gzip -d   lxd-conf.bin.tar.gz`    
  `tar -xvaf lxd-conf.bin.tar.gz -C ~/`
    
#### 5. Now in your Linux shell session run this:

  `cp ~/bin/.bash* ~/bin/.profile   ~/`   
  `source ~/.profile`   

That will setup your environment and give you some aliases & stuff to make things a little easier.
        
See above for viewing your aliases, etc.
    
----
## Appendix 
#### Individual files & links if you can't or would rather not unzip & untar the packaged lxd-conf.bin.tar.gz file -

##### For your termina vm like 'dev':   
- `curl -L http://bit.ly/2HKxAYJ -o  lxc.bashrc`   
- `curl -L http://bit.ly/2qTDOez -o .lxc.bash_aliases`   
- `curl -L http://bit.ly/2qSVLuz -o .lxc.termina_aliases`  
   
##### For your container like 'stretch':   
- `curl -L http://bit.ly/2HJzR6s -o .bashrc`   
- `curl -L http://bit.ly/2qRX9NR -o .bash_aliases`   
- `curl -L http://bit.ly/2JrjfNV -o .bash_profile`   
- `curl -L http://bit.ly/2FdRJ4f -o .profile`   
- `curl -L http://bit.ly/2Ff66VZ -o name`   
   
##### For both termina & container:   
- `curl -L http://bit.ly/2FfbKay -o mywanip`   
- `curl -L http://bit.ly/2FefaKH -o transfer.sh`   
- `curl -L http://bit.ly/2HNFS1V -o screenfetch`   

----
~Denny   
----
**P.S.** If you'd like any aliases added or anything you'd like to add to the `.bashrc`, etc. please let me know.