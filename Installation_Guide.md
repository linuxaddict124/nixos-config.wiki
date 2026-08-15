# Introduction
You are probably here because you want to install LANC (LinuxAddict's NixOS Configuration) on your system. In this wiki page, you will be taught how to install LANC on your system! Though if you haven't already, it is recommended to reinstall NixOS before doing this. 

## Minimum Requirements
To install LANC, make sure you at least have:
- 1-2 GB of RAM
- 1 GHz CPU
- 30 GB of storage
- 2 GB swap

## Recommended Requirements
These are the recommended specs to have to install LANC:
- 3-4 GB of RAM
- 1.60 GHz CPU
- At least 50 GB of storage
- 6 GB swap

## Installation Guide
As of now, there is only 3 methods to install this NixOS Config, and it'll remain likely that it'll not change.

### Method 1: Manual Installation
Make sure you set up your drive and they're mounted at `/mnt` and the directories inside first. Once you confirm it is, run this command:

```
nixos-generate-config --root /mnt
```

There will be 2 files in the config. Please delete the file `configuration.nix` and only that file.

```
rm /mnt/etc/nixos/configuration.nix
```

Once you deleted the file, clone the GitHub repo:

```
git clone https://github.com/linuxaddict124/nixos-config.git
```

After that, run this command:

```
cp -r nixos-config/dotfiles/. /mnt/etc/nixos/
```

When the files are cloned, make sure to modify all of the files in order to set up your user account. Once you are done doing that, run this command:

```
nixos-install --flake /mnt/etc/nixos#nixos
```

Remember to use `passwd` on your new user account once you're done!

### Method 2: install.sh method
Make sure you set up your drive and they're mounted at `/mnt` and the directories inside first. Once you confirm it is, run this command:

```
nixos-generate-config --root /mnt
```

There will be 2 files in the config. Please delete the file `configuration.nix` and only that file.

```
rm /mnt/etc/nixos/configuration.nix
```

Once you deleted the file, clone the GitHub repo:

```
git clone https://github.com/linuxaddict124/nixos-config.git
```

Make sure you're in the folder

```
cd nixos-config
```

After that, run this command:

```
./install.sh
```

Make sure you select Installation when using install.sh and now you do the rest.

### Method 3: Lazy Installation (NOT RECOMMENDED)
You don't need to reinstall NixOS to do this method. To start it off, run this command:

```
git clone https://github.com/linuxaddict124/nixos-config.git
```

Then `cd` into the folder

```
cd nixos-config
```

Once you have done that, run this command:

```
sudo ./install.sh
```

Make sure to select the Replace option when prompted to.