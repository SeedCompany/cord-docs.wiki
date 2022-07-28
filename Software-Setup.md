# Software Setup Instructions
1. Update your system by running the following command, `softwareupdate --all --install --force`
2. Check if Xcode Command Line Tools is installed on your Mac; from your terminal window run the following command, `xcode-select -p`. This will return the path to the tool if CLT is already installed. 
- If not already installed then:
> 1. Open Terminal and type the following command: xcode-select --install
> 2. In the new dialog window, confirm you want to install the Xcode tools
> 3. Agree to a license agreement and wait for the installation process to complete. It might take a while.
3. Check if Homebrew is already installed; from your terminal window run `brew -v`.  If not found, then download and install Homebrew by running the following command:
> - `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` or copying from the Homebrew website, [here](https://brew.sh/)
> > - To update Homebrew, run brew update in Terminal
> > - To find out what packages need updating, run brew outdated in Terminal 
> > - To update a specific package, run brew update package name in Terminal. 
4. Ensure you have zsh shell and oh-my-zsh shell installed; In order to install oh-my-zsh you will first need to install Zsh 
- from your terminal window run `zsh --version` to confirm whether Zsh has been installed. 
> - If Zsh has been installed verify you have a .zshrc file in your home directory. 
> - If oh-my-zsh has been installed verify you have a .oh-my-zsh file in your home directory.
> #### Zsh
- If Zsh is not installed run the following command to install Zsh: `brew install zsh`
- After Zsh is installed you will need to add the new binary path to /etc/shells by running the following commands:
> - 1. ensure user write permissions are added to the /etc/shells file: `sudo chmod u+w /etc/shells`
> - 2. append the new zsh binary path in /etc/shells: `sudo bash -c "echo $(brew --prefix)/bin/zsh >> /etc/shells"`
- Verify Zsh is set as your default shell; run `echo $SHELL` from a new terminal to confirm.  Expected result: `/usr/local/bin/zsh` or similar
> - If Zsh is not your default, make it your default by running the following command: `chsh -s $(which zsh)` or run the following command specifying the correct shell to use, e.g. `chsh -s /usr/local/bin/zsh`
> - Confirm Zsh is now your default by re-running the command `echo $SHELL`;  Expected result: `/usr/local/bin/zsh` or similar
> - You can also test by running the command `$SHELL --version`; Expected result: `zsh 5.9` or similar
> #### Oh-My-Zsh
- Once Zsh has been installed and is the default shell you can install Oh-My-Zsh by running the following command: `sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"`
> - Once installed you can add plugins as desired to your .zshrc file; Suggested plugins include:
> > - `plugins=(git docker github brew direnv docker-compose yarn fzf zsh-interactive-cd)`
> #### .zshrc 
> > - After completing the oh-my-zsh install open the .zshrc file and add the following exports to the file. Be sure to save the file:
> > > - export EDITOR=code # whatever your ide binary is such as webstorm64 or code
> > > - export NODE_NO_WARNINGS=1 # optional
> > > - export AWS_SDK_LOAD_CONFIG=true
> > > - export NODE_ENV=development
> > > - export PATH="/usr/local/sbin:$PATH"
5. If needed, remove any global NPM installs by running the following commands:
- `sudo rm -rf /usr/local/{lib/node{,/.npm,_modules},bin,share/man}/{npm*,node*,man1/node*}`
- `sudo bash -c "rm -rf /usr/local/{lib/node{,/.npm,_modules},bin,share/man}/{npm*,node*,man1/node*}"`
6. Install below software using the following brew commands from a new terminal window
- `brew install git`
- `brew install hub`
- `brew install node`
- `brew install yarn`
- `brew install gpg`
- `brew install stripe/stripe-cli/stripe`
- `brew install awscli`
- `brew install --cask authy`
- `brew install --cask rectangle`
- `brew install --cask gitify`
- `brew install --cask sfdx`
- `brew install --cask docker`
7. 
8. 