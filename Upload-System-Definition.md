#####Previous Step - [Edit System Definition](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Edit-Storage-System-Definition)

***

######If you have not created a system definition JSON file, please do so now by following the steps listed in the previous step listed above.

**Upload** your **system definition** file.  I will assume you file is called ```my-system.json```, replace with your actual file name, if different.

```bash
$ systems-addupdate -v -F my-system.json
```

The output should look like this:

```
:)
```

**Verify** that your **upload** was successful:

```bash
$ systems-addupdate -v -F my-system.json
```

The output should look like this:

```
:)
```

**Verify** that you can **list directory contents** on your newly registered system:

```bash
$ systems-addupdate -v -F my-system.json
```

The output should look like this:

```
:)
```

***

#####Next Step - [Verify Registered System](https://github.com/identifier-services/Identifier-Services-Portal/wiki/Verify-System)