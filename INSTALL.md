To install the tranzact-blockchain, follow the instructions according to your operating system.

# If you are farming the Maize fork:

We were informed by a user that we had some conflicting ports with the Maize fork.  Unfortunately one of those conflicts was with our full node tcp port (8655) and Maize's full node rpc port. This conflict will not allow you to connect to tranzact peers while running the Maize full node.

Therefore, if you want to mine Maize alongside our fork, please use the following workaround.

1. Make sure you have updated Tranzact to the newest version.
2. Stop all Tranzact and Maize services:
```bash
pkill tranzact && pkill maize
```
3. Open the Maize config file (home)/.maize/mainnet/config/config.yaml
4. Find and replace 8655 with 8677 in the Maize config.yaml file
5. Start all Tranzact services:
```bash
tranzact start all
```
6. Start all Maize services:
```bash
maize start all
```

# We request that you run timelords if possible
We are a new network and we want to be able to support the capacity of the early network growth and prevent potential stalls by having ample timelords.  If you are installing from source, please consider running a timelord. it will increase the stability of the network and will (slightly) increase your odds of winning a block if the network is ever stressed.

# For Chia Farmers that want to join us
You can farm Tranzact using OG anf NFT Chia&reg; plots. And we would love to have you! 

However, in order to farm your Chia&reg; plots on this or any other fork, you are required to enter the mnemonic seed of the private key that you created those Chia&reg; plots with.

If you have been farming to the same wallet of the private key that your plots were created with, as a precaution, and before farming any Chia&reg; fork, you should do the following. 

1. Create a new Chia&reg; private key (which will create a new wallet).
2. Move the XCH in the old wallet to the newly created wallet.
3. Set the farming reward address in (home)/.chia/mainnet/config/config.yaml to the new wallet address and restart your Chia&reg; services.

This will ensure that even if someone gets your mnemonic seed they would have no XCH to steal, and technically could only use it to farm your plots.

We suggest anyone that is farming other forks do the same with those wallets.

After installing, follow the remaining instructions in the [Quick Start Guide](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/Quick-Start-Guide) to run the software. You should read the [release notes](https://github.com/Tranzact-Network/tranzact-blockchain/releases) and the wiki/repository [FAQ](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/FAQ).

| Jump to: | [Windows](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/INSTALL#Windows) |[MacOS](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/INSTALL#MacOS) | [Ubuntu](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/INSTALL#ubuntudebian) | [CentOS / Red Hat](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/INSTALL#centosred-hatfedora) | [WSL2](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/INSTALL#WSL2) | [Amazon Linux 2](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/INSTALL#amazon-linux-2) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
 
All keys and plots from version prior to Beta 8 (released July 16, 2020) are deprecated and can be deleted. Plots from both Beta 8 and newer should work on mainnet. 

## Minimum Specs
The minimum supported specs are that of the Raspberry Pi 4:178,553

* Quad core 1.5Ghz CPU (must be 64 bit)
* 2 GB Ram
* Python 3.7 and above

## Drive format support

Tranzact plot files are at least 108GB in size (for K32). To plot successfully requires drives formatted to support large files; e.g. NTFS, APFS, exFAT, ext4, etc. Do not use drives with FAT formatting (FAT12, FAT16, or FAT32) or else plotting will fail. Future versions of Tranzact will check for unsupported drives, but for now it's up to each user to check their drive format.

## Sleep kills plots

The Tranzact plotting process takes multiple of hours to complete. If the computer or hard drives goes to sleep during the plotting process, the plotting fails and you will need to start over. Please ensure all sleep, hibernate and power saving modes for your computer and hard drives are disabled before starting the Tranzact plotting process. In the future, Tranzact will have resume plot feature. In the meantime, if you do get a failed plot, delete all `*.tmp` files before starting a new plot.

# Windows

Install the Windows installer - [Latest Releases](https://github.com/Tranzact-Network/tranzact-blockchain/releases)

As the Tranzact code signing certificate is new you will likely have to ask to keep the download and when you run the installer, you will have to choose "More Info" and "Run Anyway" to be able to run the installer. There is no need to use the command line. Some Windows anti-virus applications are seeing the download as a false positive. You can see the entire source code and build method here so we think it's safe for you to ask those tools to ignore it. Running the installer while plotting on a previous version will stop your plotting process, so be careful.

You can now proceed to the [Quick Start Guide](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/Quick-Start-Guide)

# macOS
macOS Mojave (10.14.x) or newer is required.

<!--Install the macOS .dmg installer - [Latest Releases](https://github.com/Tranzact-Network/tranzact-blockchain/releases)

When the installer first runs it will import or create multiple keys and add them to the macOS keychain. You may be prompted up to 3 times for your password. We suggest choosing "always allow."

You can now proceed to the [Quick Start Guide](https://github.com/Tranzact-Network/tranzact-blockchain/wiki/Quick-Start-Guide)-->

To build a development version, make sure [brew](https://brew.sh/) is available before starting the setup and that python 3.7 or newer is installed.

To install the cli:
```bash
git clone https://github.com/Tranzact-Network/tranzact-blockchain.git

cd tranzact-blockchain

sh install.sh

. ./activate

sh install-timelord.sh

```

to install the gui:
```bash
sh install-gui.sh

cd tranzact-blockchain-gui

npm run electron &
```

# Ubuntu/Debian

We have an [experimental GUI installer](https://github.com/Tranzact-Network/tranzact-blockchain/releases) (x86_64) for Ubuntu 18.04 Desktop and newer and Debian Buster w GUI and newer. There is also an experimental [GUI installer for ARM64](https://github.com/Tranzact-Network/tranzact-blockchain/releases) Ubuntu and Debian/Raspberry Pi OS 64. Binary CLI tools can be found in `/usr/lib/tranzact-blockchain/resources/app.asar.unpacked/daemon/`

Follow below install instructions for Ubuntu 20.04 LTS. If you are installing on Ubuntu 18.04 LTS you should use Python 3.7 instead: `sudo apt-get install python3.7-venv python3.7-distutils python3.7-dev git lsb-release -y`
```bash
sudo apt-get update
sudo apt-get upgrade -y

# Install Git
sudo apt install git -y

# Checkout the source and install
git clone https://github.com/Tranzact-Network/tranzact-blockchain.git --recurse-submodules
cd tranzact-blockchain

sh install.sh

. ./activate

sh install-timelord.sh

# The GUI requires you have Ubuntu Desktop or a similar windowing system installed.
# You can not install and run the GUI as root

sh install-gui.sh

cd tranzact-blockchain-gui
npm run electron &
```

To Update/Upgrade from previous version
```bash
cd tranzact-blockchain
. ./activate
tranzact stop -d all
deactivate
git fetch
git checkout tranzact
git reset --hard FETCH_HEAD --recurse-submodules

# If you get RELEASE.dev0 then delete the package-lock.json in tranzact-blockchain-gui and install.sh again

git status

# git status should say "nothing to commit, working tree clean", 
# if you have uncommitted changes, RELEASE.dev0 will be reported.
. ./activate

sh install-timelord.sh

tranzact init

# The GUI requires you have Ubuntu Desktop or a similar windowing system installed.
# You can not install and run the GUI as root
cd tranzact-blockchain-gui
git fetch
cd ..
chmod +x ./install-gui.sh
./install-gui.sh

cd tranzact-blockchain-gui
npm run electron &

```

### Troubleshooting

Sometimes stray daemons left over from previously running processes will cause strange bugs/errors when upgrading to a new version.  Make sure all daemons and tranzact processes are killed before installing or upgrading.  

This is normally done by executing `tranzact stop -d all` from the upgrade example above.  
But it doesn't hurt to double check using `ps -Af | grep tranzact` to make sure there are no tranzact processes left running.  You may have to manually kill the tranzact daemon if an install and tranzact start was performed without first running `tranzact stop -d all`

If all else fails, rebooting the machine and restarting the tranzact daemon/processes usually does the trick.

# CentOS/Red Hat/Fedora

We have an experimental [GUI installer](https://github.com/Tranzact-Network/tranzact-blockchain/releases) for RH/CentOS 8.0 and Fedora 28 and newer.

```bash
sudo yum install epel-release -y
sudo yum update -y

# Compiling python 3.7 is generally required on CentOS 7.7 and newer
sudo yum install gcc openssl-devel bzip2-devel zlib-devel libffi libffi-devel -y
sudo yum install libsqlite3x-devel -y
# possible that on some RHEL based you also need to install
sudo yum groupinstall "Development Tools" -y
sudo yum install python3-devel gmp-devel  boost-devel libsodium-devel -y

sudo yum install wget -y
sudo wget https://www.python.org/ftp/python/3.7.7/Python-3.7.7.tgz
sudo tar -zxvf Python-3.7.7.tgz ; cd Python-3.7.7
./configure --enable-optimizations; sudo make -j$(nproc) altinstall; cd ..

# Download and install the source version
git clone https://github.com/Tranzact-Network/tranzact-blockchain.git
cd tranzact-blockchain

sh install.sh
. ./activate

sh install-timelord.sh

# The GUI requires a windowing system to be installed.
# You can not install and run the GUI as root

sh install-gui.sh
cd tranzact-blockchain-gui
npm run build
npm run electron

# WSL2

You can run tranzact-blockchain in Ubuntu 20.04 LTS via WSL2 on Windows.

NOTE: WSL2 plotting is currently only *slightly* faster than plotting on the native windows client. WSL2 requires significant tweaking to set up correctly. If you find that daunting, it's probably easier to just use the native windows client.

**You can not run the GUI** as WSL2 doesn't yet support graphical interfaces from WSL2. 

## Check if you already have WSL2 or WSL1 installed:
From PowerShell, type:
```
wsl -l -v
```

If you get a listing of help topics for wsl commands, you have WSL1, and need to upgrade. To upgrade, [follow the instructions here](https://docs.microsoft.com/en-us/windows/wsl/install-win10#update-to-wsl-2). If you get a blank result or a listing of installed Linux versions, you have WSL2 and are OK to proceed.

## If WSL is not installed:
From an Administrator PowerShell:
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all
```
You will be prompted to reboot. 

## Installing a new WSL2 instance:
Install Ubuntu 20.04 LTS from the Microsoft Store and run it and complete its initial install steps. You now have a linux bash shell environment that can run linux native software on Windows.

Then follow the steps below which are the same as the usual Ubuntu instructions above with a target of Python 3.8.
```bash
sudo apt-get update
sudo apt-get upgrade -y

git clone https://github.com/Tranzact-Network/tranzact-blockchain.git
cd tranzact-blockchain

sh install.sh

. ./activate

sh install-timelord.sh

```
Running a standalone Windows wallet gui is deprecated but may return in later versions. You can run the Windows version and share keys. You can also plot in WSL2 and migrate the plots to a Windows farmed plot directory.

## Increasing the WSL Maximum Storage Capacity
WSL2 uses a Virtual Hardware Disk (VHD) to store files, and it automatically resizes as files grow. **However, the VHD has an initial maximum size of 256 GB.** Therefore, the default WSL2 VHD is probably only capable of plotting k=30 plots. To plot anything larger, you will need to increase the maximum allowable size. [Follow the guide here.](https://docs.microsoft.com/en-us/windows/wsl/compare-versions#expanding-the-size-of-your-wsl-2-virtual-hardware-disk)

## Setting a maximum limit to WSL2 memory access
If you try plotting Tranzact in WSL2 without limiting the memory access, WSL2 will use 100% of your available machine's memory, and your computer will get bogged down and begin swapping memory to your hard drive. This will severely cripple your plotting speeds. To set the maximum memory that WSL2 is allowed to use, create a configuration file [as described in this guide](https://www.bleepingcomputer.com/news/microsoft/windows-10-wsl2-now-allows-you-to-configure-global-options/).

## WSL VHD Plotting Nuances
Plotting within WSL2 can write to either the native VHD (which is EXT4) or to any other drive, which can be NTFS or any other FS-type. Writing to the native VHD is faster than writing out to another drive.

Plotting uses three commands for directory control:

`-t` for initial temp directory. Phases 1 and 2 happen here.

`-2` for secondary temp directory. Phase 3 (compression) happens here.

`-d` for final destination. Phase 4 happens here.

Plotting works such that `-t` and `-2` require the exact same amount of storage space. Therefore, if `-t` and `-2` point to the same drive, that drive needs 2x the final file size + 1x the max working file size.

For maximum speed, `-t` and `-2` should be inside the WSL2 filesystem. Something like: `-t ~/tranzact_temp -2 ~/tranzact_temp`. Just beware that the WSL2 VHD will need a much larger maximum capacity.

`-d` can point to any other drive for the final destination.


# Amazon Linux 2

```bash
sudo yum update -y
sudo yum install python3 git -y

git clone https://github.com/Tranzact-Network/tranzact-blockchain.git
cd tranzact-blockchain

sh install.sh

. ./activate

sh install-timelord.sh

