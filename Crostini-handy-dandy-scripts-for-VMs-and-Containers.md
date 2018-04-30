#### If you like you can check out some scripts I wrote for Crostini: termina and containers.
**Disclaimer:** *These scripts mainly just provides some aliases to the full commands so it may not be beneficial to many.*

> scripts source are in: [scripts](https://github.com/DennisLfromGA/CBC-Projects/tree/crostini/scripts)

*Here's how to do it ...* 
( And like @Jim says: _Please read **all** the words ..._ ;-)

----
## Part 1 (for VMs) - In your Termina shell session -
    
#### 1. Sign-in to your account then open a crosh session using:

  <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>t</kbd>

#### 2. Get into your Termina shell named *'termina'* or *'dev'* or whatever you named it:

  `vmc start termina` 

\- or if it's already started -
 
  `vsh termina`

#### 3. Then enter this: 

  `curl -L http://bit.ly/2HAM6TH -o $LXD_CONF/Crostini-extractor.sh`

That will download a self-extracting file to '`/mnt/stateful/lxd_conf`'
    
#### 4. Then enter this to extract *and install* the files: 

  `sh $LXD_CONF/Crostini-extractor.sh`   
 
#### 5. Your Termina session is now installed *and setup*.

Your environment now has some aliases & stuff to make things a little easier.
To see what aliases are defined just run:

  `al`
        
You can see shortcuts for a lot of often used commands, if you forget or want to look for those with 'lxc' for example just run this:

  `alf lxc`
        
**Important:** *Each time you start your Termina session you will need to run __Step 4__ again.*
   
   
----
## Part 2 (for Containers) - In your Linux container shell, like penguin, stretch, etc. -
    
#### 1. Get into your Linux container shell like *'penguin'*, *'stretch'* or whatever you named it:

  `run_container.sh --container_name=penguin --shell --user=<username>`
    
Substitute the *container_name* and *\<username\>* to match your situation.

#### 2. Then make sure you're in your `$HOME` directory
    
  `cd`
    
#### 3. Then enter this: 

  `sudo apt-get install curl wget`   

  `curl -L http://bit.ly/2HAM6TH -o ~/Crostini-extractor.sh`

\- or if 'curl' still can't be found -   

  `wget -q http://bit.ly/2HAM6TH -O ~/Crostini-extractor.sh`   

That will download a self-extracting file to your `$HOME` folder.
    
#### 4. Then enter this to extract *and install* the files: 

  `sh ~/Crostini-extractor.sh`   

#### 5. Your Linux session is now installed *and setup*.

Your environment now has some aliases & stuff to make things a little easier.
        
See above for viewing your aliases, etc.
    
----
## Appendix 
#### Individual files & links if you can't or would rather not unzip & untar the packaged lxd-conf.bin.tar.gz file -

##### For your termina vm like 'termina':   
- `curl -L http://bit.ly/2HKxAYJ -o  lxc.bashrc`   
- `curl -L http://bit.ly/2qTDOez -o .lxc.bash_aliases`   
- `curl -L http://bit.ly/2qSVLuz -o .lxc.termina_aliases`  
   
##### For your container like 'penguin':   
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