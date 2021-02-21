## Windows Subsystem Linux

If you're going to run `stir` in WSL1, [Ubuntu 18.04](https://www.microsoft.com/en-us/p/ubuntu-1804-lts/9n9tngvndl3q?activetab=pivot:overviewtab) seems to be the best option (at least out of what we've tested here.)

Use our [WSL setup script](https://github.com/EMRL/wsl-setup) to get your minimal development environment setup fast.

### Known issues with WSL
- `stir` sometimes has problems shutting down wp-cli's Wordpress server [Ubuntu 18.04]
- Git functionality will not work in Windows folders, only in the Linux filesystem [Ubuntu all versions, fix included in [this script](https://github.com/EMRL/wsl-setup)]
- A bug with `sleep` causes some ugly timing issues [Ubuntu 20.04]
- `mysql` install can be glitchy due to permissions [Ubuntu all versions]

#### Fix: occasional bug with `sleep` causes some ugly timing issues [Ubuntu 20.04]
If you see console output such as `sleep: cannot read realtime clock: Invalid argument` run the commands below to downgrade your libc6 package and fix the issue. 
```
wget https://launchpad.net/~rafaeldtinoco/+archive/ubuntu/lp1871129/+files/libc6_2.31-0ubuntu8+lp1871129~1_amd64.deb
sudo dpkg --install libc6_2.31-0ubuntu8+lp1871129~1_amd64.deb
sudo apt-mark hold libc6
sudo apt --fix-broken install
sudo apt full-upgrade
```

#### Fix: Issues with mysql root password
https://devanswers.co/how-to-reset-mysql-root-password-ubuntu/