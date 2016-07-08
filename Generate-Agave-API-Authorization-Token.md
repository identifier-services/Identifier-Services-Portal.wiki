#####Previous Step - [Store Client Keys](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Store-Client-Keys)

***

######If you have not stored your client keys, please follow the previous step listed above.

**Generate** and store an **authentication token** using your CyVerse username and password.

```bash
$ auth-tokens-create -S -u "$AGAVE_USERNAME" -p "$AGAVE_PASSWORD"
```

If your authentication token **expires**, you may **refresh** it with the following command:

```bash
$ auth-tokens-refresh -S
```

***

#####Next Step - [Edit System Definition](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Edit-Storage-System-Definition)