## Pre-Installation

### Terminal font
To display special characters (directory icon, file icon etc.) your terminal needs font, that supports them such as [NerdFonts](https://github.com/ryanoasis/nerd-fonts).

## Installing
### Compiling
1. Make sure, You have `gcc` and `make` installed
2. Clone the repository, run `make` and `sudo make install`:
```shell
git clone https://github.com/jszczerbinsky/ptSh
cd ptSh
make
sudo make install
```

### Installing already compiled package
1. Download zip archive from the [latest](https://github.com/jszczerbinsky/ptSh/releases/latest) release
2. Extract it to `/usr`
```shell
sudo unzip -d /usr [archive name].zip
```

### Copy default config file to Your .config
```shell
mkdir -p ~/.config
mkdir -p ~/.config/ptSh
cp /usr/share/ptSh/config ~/.config/ptSh/config
```

## If something doesn't work
Note, that ptSh is still in beta releases and it may not work perfectly.
It has been tested only on Linux, so if You try to install it for example on MacOS
and it doesn't work - just create an Issue and describe Your problem. I want ptSh to be 
multi-platform and creating an Issue lets me know, that something should be fixed.