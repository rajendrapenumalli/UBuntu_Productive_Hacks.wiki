#### To Start particular Folder in GUI Mode

$ nautilus /home/

or 

$ xdg-open /dir-path

### To open Folders

$ xdg-open https://www.google.com/

$ xdg-open Downloads

$ xdg-open Documents

$ xdg-open Music

### Power Off Laptop
$ sudo power off

$ shutdown -h (time in minutes)

$ TZ=IST date

$ TZ=PST date

$ TZ=CST date


### Important Commands

$ df -h

$ zip Files.zip Check.txt Test.txt Output.txt

$ unzip Files.zip

### To out put on screen and write into file

$ mycoolapp arg1 arg2 input.file | tee my.log


### Creating Command Alias

* Step-1: Edit bashrc file

  $ vim ~/.bashrc


* Step-2: Go to the end of the file. and Add the alias command

   alias aliasname='commands'


* Step-3: write and quit

  :wq

* Step-4: Install the .bashrc.

  $ source ~/.bashrc
 



#### References:
*  https://vitux.com/40-most-used-ubuntu-commands/


