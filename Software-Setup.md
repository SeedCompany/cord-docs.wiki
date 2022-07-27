# Software Setup Instructions
1. Check if Xcode Command Line Tools is installed on your Mac; from your terminal window run the following command, `xcode-select -p`. This will return the path to the tool if CLT is already installed. 
- If not already installed then:
> 1. Open Terminal and type the following command: xcode-select --install
> 2. In the new dialog window, confirm you want to install the Xcode tools
> 3. Agree to a license agreement and wait for the installation process to complete. It might take a while.
 
2. Ensure you have zsh shell and oh-my-zsh shell installed; 
- from your terminal window run `zsh --version` to confirm. You should have a .zshrc and .oh-my-zsh file in your home directory.
- Verify Zsh is set as your default shell; run echo $SHELL from a new terminal to confirm.  Expected result: `/usr/local/bin/zsh` or similar
3. Check if Homebrew is already installed; from your terminal window run `brew -v`.  If not found, then download and install Homebrew 
4. Go to Apollo Studio [here](https://studio.apollographql.com/org/seed-company/graphs)
5. Click the `+ New Graph` button.