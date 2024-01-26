## Reference Information

Helpful for configuring/debugging NVM/NPM, Terraform, and other path/environment-sensitive CLI tools. To avoid potential pitfalls configuring and setting environment during Bash (and/or ZSH) on OS or Terminal process startup.  

#### Startup Order is described in
* [Linux forums](https://www.baeldung.com/linux/bashrc-vs-bash-profile-vs-profile)
* [Unix StackExchange](https://unix.stackexchange.com/questions/439042/debian-read-order-of-bash-session-configuration-files-inconsistent)

#### When Bash is started for **OS login in terminal or launched with -l/--login flag** (or a few other contexts or environment configuration) Bash will read configuration files in the following order: 

   1. ```/etc/profile``` This file (applies to **configuration for ALL users**) 
   2. ```~/.bash_profile```  ✕ (if this file found => ALL the files below this one would be ignored) ✕
   3. ```~/.bash_login```  ✕ (if this file found => ALL the files below this one would be ignored)  ✕
   4. ```~/.profile```  ✕ (if this file found and neither 2. or 3. were => it will be executed after 1.)  ✕
   
The above behavior can be stopped by flag --noprofile. To find out more read applicable sections in  ```man bash ```

#### When Bash is started as **authenticated user's interactive session** the home directory file read by bash is ```~/.bashrc``` (for zsh it is ```~/.zshrc```), which alternatively can be force-read by using flag ```--rcflie```


[This unix.stackexchange.com answer](https://unix.stackexchange.com/questions/439042/debian-read-order-of-bash-session-configuration-files-inconsistent) describes how one can include optionally read profile-files "matryoshka" (AKA nested-doll) style to avoid default behavior pitfalls and make your Bash behavior predictably consistent.

