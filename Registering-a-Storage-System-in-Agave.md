##Registering a Storage System in Agave

The Identifier Services Portal allows users to register files from their own systems without moving any data.  In order to do this, the user must register their system and user account credentials with Agave on CyVerse.  We have decided against including this functionality in the portal for the time being to avoid the tricky issue of handling user credentials.  Users must instead register their systems using the Agave API Command Line Interface.

Please follow these steps to register your storage system with Agave on CyVerse.  You may skip any steps that you have previously completed (such as installing Git).

1. Install Git
2. Clone Repo
3. Initialize Tenant
4. Create Token
5. Edit Storage System Definition and Authorization Credentials
6. Upload System Definition
7. Verify System
8. Verify Directory Content Listing
9. Grant Identifier Services Read-Only Permission to System