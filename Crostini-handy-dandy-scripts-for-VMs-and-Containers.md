#### If you like you can check out some scripts I wrote for termina and containers.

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

Then change directories to the '`lxd_conf`' folder:

  `cd /mnt/stateful/lxd_conf`

#### 3. The enter this: 

  `curl -L http://bit.ly/2qOm9FR -o lxd-conf.bin.tar.gz`

( If the link doesn't work let me know and I'll generate a new one. )

That will download the tar gzip file to '`/mnt/stateful/lxd_conf`'
    
#### 4. Then enter this to extract it and place it in `/mnt/stateful/lxd_conf/bin`: 

  `gzip -d   lxd-conf.bin.tar.gz`   
  `tar -xvaf lxd-conf.bin.tar -C $LXD_CONF`

Here's a list of the files you should now have in '`bin/`'
```    
    ls -la bin/
        total 276K
        drwxr-xr-x 1 denny denny  200 Apr 22 16:57 .
        drwxr-xr-x 1 denny denny  484 Apr 22 17:34 ..
        -rw-r--r-- 1 denny denny 3.5K Apr 22 15:08 .bash_aliases
        -rw-r--r-- 1 denny denny 2.4K Apr 22 15:13 .bashrc
        -rw-r--r-- 1 denny denny 2.2K Apr 22 15:08 .lxc.bash_aliases
        -rw-r--r-- 1 denny denny 2.6K Apr 22 15:33 lxc.bashrc
        -rw-r--r-- 1 denny denny  464 Apr 22 16:13 .lxc.termina_aliases
        -rwxr-xr-x 1 denny denny  387 Apr 22 15:08 mywanip
        -rwxr-xr-x 1 denny denny  20K Apr 22 15:08 name
        -rwxr-xr-x 1 denny denny 226K Apr 22 15:08 screenfetch
        -rwxr-xr-x 1 denny denny 2.1K Apr 22 16:57 transfer.sh
```
 
#### 5. Now in your Termina session run this:

  `.   $LXD_CONF/bin/lxc.bashrc`

That will setup your environment and give you some aliases & stuff to make things a little easier.
To see what aliases are defined just run:

  `al`
        
You can see shortcuts for a lot of often used commands, if you forget or want to look for those with 'lxc' just run this:

  `alf lxc`
        
**Important:** *Each time you start your Termina session you will need to run Step 5 again.*
   
   
   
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

( If the link doesn't work let me know and I'll generate a new one. )

That will download the tar gzip file to your `$HOME` folder.
    
#### 4. Then enter this to extract it and place it in '`~/bin`': 

  `gzip -d   lxd-conf.bin.tar.gz`    
  `tar -xvaf lxd-conf.bin.tar -C ~/`
    
#### 5. Now in your Linux shell session run this:

  `cp ~/bin/.bash*    .`   
  `.    ./.bashrc`

That will setup your environment and give you some aliases & stuff to make things a little easier.
        
See above for viewing your aliases, etc.
    

----
~Denny   
----
**P.S.** If you'd like any aliases added or anything you'd like to add to the `.bashrc`, etc. please let me know.