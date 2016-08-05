#####Previous Step - [Verify Directory Listing](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Verify-Directory-Content-Listing)

***

In order to register files on your system with your Identifier Services project, the Identifier Services Portal will need read access to your storage system.  Please grand Read-Only permission to the portal's CyVerse user, idsvc_user:

```bash
$ systems-roles-addupdate --roleusername idsvc_user --role GUEST foobar-corral
```

Output should look like:

```
Successfully added roles for user idsvc_user
```

######If your authorization token has expired, please refer to [Generate Agave API Authorization Token](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Generate-Agave-API-Authorization-Token).

***

#####Back to the Beginning - [List of Steps to Register a System](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Registering-a-Storage-System-in-Agave)