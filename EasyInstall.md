# Easy Install (or not)
We create a script that automatically tries to install everything you need to get iKy running
This script is really new and tries to help those who don't have so much technical knowledge

It is tested in **ubuntu 18.04** and **Kali**

## Steps to follow

Clone repository
```shell
git clone https://gitlab.com/kennbroorg/iKy.git
```

Move to the EasyInstall directory
```shell
cd $IKY_CLONE/install/iKyEasyInstall # Replace $IKY_CLONE with the corresponding directory
```

Run the following command
```shell
./iKyEasyInstall.sh # At some point the script will request credentials for sudo
```

This script tries to execute all the steps of the manual installation (Maybe I can't, we're sorry for that)