# Setup a debugging and testing environment
To debug any code you create, you will have to have PHP 7.4, any version of PostgreSQL, any version of Git, and any version of the GitHub CLI.

Make sure you follow each step in order! If you skip any or go out of order, many commands will not work!

## Prerequisites
### Linux
None!
### Mac
You need Homebrew.
#### Install Homebrew
1. Open the Terminal app
2. Install Homebrew by typing the following in the terminal:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
### Windows
None!
### Chromebook
You need to be in developer mode and have Chromebrew installed
#### Enable developer mode
First off, this will wipe all your data, so you might not want to do this. But it is the only way!
1. Turn on your Chromebook.
2. Press and hold the `Esc` key, refresh key, and the power button at the same time.
3. When the `Chrome OS is missing or damaged. Please insert USB stick.` message shows up, press and hold the `Ctrl` and `D` keys at the same time.
4. Press `Enter` if required.
5. Wait for the device to restart and go through the Chromebook setup process.
6. You will get a screen saying that OS verification is off. Keep in mind this screen will happen every single time you boot up. Simply press `Ctrl` and `D` to restart successfully.
#### Install Chromebrew
1. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open Crosh.
2. Type
```bash
shell
```

3. If you are on a rooted Google OnHub, type
```bash
passwd chronos
```
enter a password twice (input may be hidden), type
```bash
su - chronos
```
and enter your password a third time.

4. Type
```bash
curl -Ls git.io/vddgY | bash
```

## Install PHP
### Linux
1. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open Terminal.
2. Type the following:
```shell
sudo apt install php7.2-cli
sudo apt install hhvm
```
### Mac
1. Open the Terminal app
2. Install PHP by typing the following in the terminal:
```bash
brew install php@7.4
```
### Windows
### Chromebook

