#####Previous Step - [Initialize CyVerse Agave Tenant](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Initialize-Agave-Tenant-(CyVerse))

***

######If you have not cloned the Agave API CLI, or initiated CyVerse as the Agave tenant, please follow the previous step listed above.

You may use an existing client, or create a new one.  All users should have at least the DefaultApplication client, so it is not necessary to create a new client, although you may prefer to do so.

**Option 1, Create new Client:**

(the -S flag stores the new client's keys)

```bash
$ clients-create -N cli_client -D "CyVerse IDS client" -u "$AGAVE_USERNAME" -p "$AGAVE_PASSWORD" -S
```

**Option 2, Use Existing Client:**

List existing clients:

```bash
$ clients-list -u $AGAVE_USERNAME -p $AGAVE_PASSWORD
```

The output may look something like this:

```
DefaultApplication
some_other_client
```

Store keys for an existing client:

```bash
nevermind, there doesn't seem to be anyway to use an existing client
```

***

#####Next Step - [Generate Agave API Authorization Token](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Generate-Agave-API-Authorization-Token)