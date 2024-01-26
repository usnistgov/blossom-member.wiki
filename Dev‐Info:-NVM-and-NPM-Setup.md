## The dashboard projects utilize Node/TypeScript and React/Vite frameworks.

### The method of Node deployment **preferred by the team** uses NVM for Node version management

If you want to have easier way to manage your Node versions you can install NVM in the following way: 

### For Brew-based installation on MacOS

1. Install NVM 
```
brew install nvm
``` 

2. Create NVM working directory (usually ~/.nvm, which is the same path as $HOME/.nvm, unless $HOME was redefined)
```
mkdir ~/.nvm
```

3. Append the NVM to **your default shell** (the Latest MacOS default is zsh, though yours can be another shell engine, e.g. bash). To determine your default shell inside your terminal application (iTerm/iTerm2, bash, zsh, etc.) type ``` echo $SHELL ``` if response is ``` /bin/bash ``` then your shell is bash, if your response is ``` /bin/zsh ```, then your shell is zsh. 


4. On MacOS the best course of action can be obtained by the recommendation from brew itself ``` brew info nvm ```. The admin configuration of brew depends on your MacOS setup! So, NVM can be installed as a **local-user-style** or **all-users-style** installation. In case of **local-user-style** install the ``` brew info nvm ``` command demonstrates the following suggestion:
```
==> nvm: stable 0.39.7 (bottled), HEAD
<.....skipped.......>

Add the following to your shell profile e.g. ~/.profile or ~/.zshrc:
export NVM_DIR="$HOME/.nvm"
  [ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"  # This loads nvm
  [ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"  # This loads nvm bash_completion

You can set $NVM_DIR to any location, but leaving it unchanged from
/opt/homebrew/Cellar/nvm/0.39.7 will destroy any nvm-installed Node installations
upon upgrade/reinstall.

<.....skipped.......>
```
-------
