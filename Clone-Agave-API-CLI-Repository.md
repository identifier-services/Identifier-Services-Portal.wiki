#####Previous Step - [Installing Git](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Install-Git)

***

######If you do not have Git installed on your local system, please follow the link above to download an installer.

Create a directory called Agave (or another name that you prefer):

```bash
$ mkdir ~/Agave
```

#####Clone the repository:

######Option 1 - Clone with Git

```bash
$ cd ~/Agave
$ git clone https://bitbucket.org/taccaci/foundation-cli
```

######Option 2 - Download

Download the [Agave API CLI respository](https://bitbucket.org/taccaci/foundation-cli/downloads), and unzip into your new ~/Agave folder.


#####Configuration:

Add the following lines to your shell login config file (e.g. ~/.bash_profile):

```bash
# Include the Agave API bin directory in your PATH
export PATH=$PATH:~/Agave/foundation-cli/bin

# Export environment variables for your CyVerse login credentials
export AGAVE_USERNAME=...   
export AGAVE_PASSWORD=...
```

Source your config file for the changes to take effect.

```bash
$ source ~/.bash_profile
```

***

#####Next Step - [Initialize CyVerse Tenant](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Initialize-Agave-Tenant-(CyVerse))