# Software Setup Instructions

> 1. Create a file called `initial-setup.sh` and copy the contents of the script below into it.
> 2. to make it executable open the terminal and navigate to the directory where the file is located and run `chmod +x initial-setup.sh`
> 3. in the terminal, while still in the directory run the script with `./initial-setup.sh`.

```zsh
# Install Homebrew
which brew || /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Check if it's arm processor (Mac M1 or higher)
if [[ $(uname -p) == 'arm' ]]; then
  eval "$(/opt/homebrew/bin/brew shellenv)"
fi

# Attempt to get env vars new data (if changed)
source ~/.zshrc || true
source ~/.zprofile || true

# Check if Homebrew installed and make sure it's callable for next steps
if ! brew -v ; then
  echo "Problem finding brew. Please restart your terminal and try again"
  exit 2
fi


# Install packages
brew install zsh git hub gpg fzf node corepack stripe/stripe-cli/stripe awscli edgedb/tap/edgedb-cli

# Enable yarn via corepack
corepack enable

# Create AWS config file as AWS nodejs lib requires it when AWS_SDK_LOAD_CONFIG=true
aws configure set region us-east-2

# Change default shell to homebrew zsh
sudo chmod u+w /etc/shells
sudo bash -c "echo $(brew --prefix)/bin/zsh >> /etc/shells"

# Install ohmyzsh & set plugins
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
sed -i'' -e 's/^plugins=\(.*\)/plugins=(git docker github brew direnv docker-compose yarn fzf zsh-interactive-cd)/' ~/.zshrc

# Necessary global env vars
cat <<EOT >> ~/.zshrc
export NODE_NO_WARNINGS=1 # optional
export AWS_SDK_LOAD_CONFIG=true
export NODE_ENV=development
EOT

# Good dev GUI apps
for app in authy rectangle gitify sf docker; do brew install --cask $app; done
```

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
> - If oh-my-zsh has been installed you should see a directory called .oh-my-zsh in your home directory. Inside the .oh-my-zsh directory you should see the oh-my-zsh.sh
> #### Zsh
- If Zsh is not installed run the following command to install Zsh: `brew install zsh`
- After Zsh is installed you will need to add the new binary path to /etc/shells by running the following commands:
> - 1. ensure user write permissions are added to the /etc/shells file: `sudo chmod u+w /etc/shells`
> - 2. append the new zsh binary path in /etc/shells: `sudo bash -c "echo $(brew --prefix)/bin/zsh >> /etc/shells"`
- Once the new binary is listed in shells, set the newly added binary path as your default shell by running the following command: `chsh -s $(brew --prefix)/bin/zsh`
> - Confirm Zsh is now your default by running the command `echo $SHELL`;  Expected result: should match the binary path just added to shells list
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
> > > - export PATH="$(brew --prefix)/sbin:$PATH"
5. If needed, remove any global NPM installs by running the following commands:
- `sudo rm -rf /usr/local/{lib/node{,/.npm,_modules},bin,share/man}/{npm*,node*,man1/node*}`
- `sudo bash -c "rm -rf /usr/local/{lib/node{,/.npm,_modules},bin,share/man}/{npm*,node*,man1/node*}"`
6. Install below software using the following brew commands from a new terminal window
- `brew install git`
- `brew install hub`
- `brew install node`
  - If when installing node you receive a message similar to this (although with varying folder/files):
  - > Error: The `brew link` step did not complete successfully
  - > The formula built, but is not symlinked into /usr/local
  - > Could not symlink share/systemtap/tapset/node.stp
  - > /usr/local/share/systemtap/tapset is not writable.
  - then you may not actually be the owner of the directory in question.  If this is the case then run the following command per whatever directory is in the error message:
  - > sudo chown -R g+w /usr/local/share/systemtap
- `brew install yarn`
- `brew install gpg`
- `brew install stripe/stripe-cli/stripe`
- `brew install awscli`
- `brew install --cask authy`
- `brew install --cask rectangle`
- `brew install --cask gitify`
- `brew install --cask sfdx`
- `brew install --cask docker`
