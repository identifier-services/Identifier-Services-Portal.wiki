#####Previous Step - [Generate Agave API Authorization Token](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Generate-Agave-API-Authorization-Token)

***

**Option 1 - Authenticate with Username and Password:**

```
{
  "id": "sftp.storage.example.com",
  "name": "Example SFTP Storage System",
  "type": "STORAGE",
  "description": "My example storage system using SFTP to store data for testing",
  "storage": {
    "host": "storage.example.com",
    "port": 22,
    "protocol": "SFTP",
    "rootDir": "/",
    "homeDir": "/home/apiuser",
    "auth": {
      "username": "apiuser",
      "password": "changeit",
      "type": "PASSWORD"
    }
  }
}
```

**Option 2 - Authenticate with SSH keys:***


***

#####Next Step - [Upload System Definition File](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Upload-System-Definition)