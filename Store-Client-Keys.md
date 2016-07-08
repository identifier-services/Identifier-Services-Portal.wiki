#####Previous Step - [Initialize CyVerse Agave Tenant](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Initialize-Agave-Tenant-(CyVerse))

***

######If you have not cloned the Agave API CLI, or initiated CyVerse as the Agave tenant, please follow the previous step listed above.

Create a new Client:

(the -S flag stores the new client's keys)

```bash
$ clients-create -N cli_client -D "CyVerse IDS client" -u "$AGAVE_USERNAME" -p "$AGAVE_PASSWORD" -S
```

(You may use an existing client, but you cannot store the keys using the CLI, you would have to look them up and store them manually.  There is no harm in creating a new client, so that is the path that I recommend.)

***

#####Next Step - [Generate Agave API Authorization Token](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Generate-Agave-API-Authorization-Token)