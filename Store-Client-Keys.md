#####Previous Step - [Initialize CyVerse Agave Tenant](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Initialize-Agave-Tenant-(CyVerse))

***

######If you have not cloned the Agave API Command Line Interface, or initiated CyVerse as your Agave tenant, please follow the previous step listed above.

Create a new Client:

(the -S flag stores the new client's keys)

```bash
$ clients-create -N cli_client -D "CyVerse IDS client" -u "$AGAVE_USERNAME" -p "$AGAVE_PASSWORD" -S
```

Rather than creating a new client, you may use an existing client, but you cannot retrieve client keys through the Agave API.  If you want to find a client's API Key and Secret Key, log in to the [Agave API Store](https://agave.iplantc.org/store/) using your CyVerse credentials and select 'Subscriptions'.  However, there is no harm in creating an additional client, so that is the path that I recommend.

***

#####Next Step - [Generate Agave API Authorization Token](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Generate-Agave-API-Authorization-Token)