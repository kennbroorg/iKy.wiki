### Configure the APIs through the backend
Once the application is installed we could load the ApiKeys manually (assuming that iKy is installed in $IKY_DIRECTORY) as follows
```shell
cd $IKY_DIRECTORY
cd backend/factories
cp apikeys_default.json apikeys.json
```
And finally edit with your favorite editor the file apikeys.json

- **Fullcontact** : Generate the APIs from [here](https://support.fullcontact.com/hc/en-us/articles/115003415888-Getting-Started-FullContact-v2-APIs)
- **Twitter** : Generate the APIs from [here](https://developer.twitter.com/en/docs/basics/authentication/guides/access-tokens.html)
- **Linkedin** : Only the user and password of your account must be loaded
- **HaveIBeenPwned** : Generate the APIs from [here](https://haveibeenpwned.com/API/Key)
- **Emailrep.io** : Generate the APIs from [here](https://emailrep.io/key)
