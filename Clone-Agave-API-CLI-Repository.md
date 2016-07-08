#####Previous Step - [Installing Git](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Install-Git)

***

For this example, we will **start in our home directory**:

```$ cd ~```

Clone the repository:

```$ git clone https://bitbucket.org/taccaci/foundation-cli```


**Add the following lines** to your shell login config file (e.g. ~/.bash_profile)

Include the bin directory in your PATH:

```export PATH=$PATH:~/agave-cli/bin```

Export environment variables for your CyVerse login credentials:

```bash
export AGAVE_USERNAME=...   
export AGAVE_PASSWORD=...
```

***

#####Next Step - [Initialize CyVerse Tenant](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Initialize-Agave-Tenant-(CyVerse))