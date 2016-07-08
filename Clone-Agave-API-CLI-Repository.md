#####Previous Step - [Installing Git](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Install-Git)

***

Create a directory called Agave (or another name that you prefer):

```bash
$ mkdir ~/Agave
```

Clone the repository:

```bash
$ cd ~/Agave
$ git clone https://bitbucket.org/taccaci/foundation-cli
```

Add the following lines to your shell login config file (e.g. ~/.bash_profile).

Include the bin directory in your PATH:

```bash
export PATH=$PATH:~/agave/foundation-cli/bin
```(Include the bin directory in your PATH)

Export environment variables for your CyVerse login credentials:

```bash
export AGAVE_USERNAME=...   
export AGAVE_PASSWORD=...
```

***

#####Next Step - [Initialize CyVerse Tenant](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Initialize-Agave-Tenant-(CyVerse))