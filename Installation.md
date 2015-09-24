Ubuntu users can use the Numix Project PPA to install the program. Simply use the following:

```bash
sudo add-apt-repository ppa:numix/ppa
sudo apt-get update
sudo apt-get install numix-folders
```

Users of other distros can use the following method:
```bash
cd /opt
git clone https://github.com/numixproject/numix-folders.git
cp numix-folders/numix-folders.desktop /usr/share/applications/
cd /usr/bin/
sudo touch numix-folders
sudo echo $'#!/bin/bash\ncd /opt/numix-folders && ./numix-folders "$1"' > numix-folders
sudo chmod +x numix-folders
```