# Setup a debugging and testing environment

To debug any code you create, you will have to have PHP 7.4 and any version of PostgreSQL. Highly recommended are: any version of Git, and any version of the GitHub CLI, and Composer. A code editor is also nice; I recommend Visual Studio Code.
Make sure you follow each step in order! If you skip any or go out of order, many commands will not work!

## Chromebook Users

You first need to enable support for native Linux apps and install `gnome-keyring`.

### Enable Linux

1. Open the `Settings` app.
2. Find and open `Linux (Beta)` on the sidebar.
3. Click `Turn on` under `Linux`.
4. Follow the instructions on screen to configure the Linux environment. Accepting the default values should be enough.

### Install `gnome-keyring`

1. From the apps screen, open `Terminal`. It will be in the folder `Linux apps`.
2. Type the following:

```bash
sudo apt-get update
sudo apt-get install -y gnome-keyring
```

To install these apps, follow the instructions for Linux below, however, when I say to "press the `Ctrl`, `Alt`, and `T` keys simultaneously to open `Terminal`", you will have to open `Terminal` from the apps screen in the folder `Linux Apps` instead.

All apps you download will be found in the folder `Linux Apps`.

## Linux

### PHP

1. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open `Terminal`.
2. Type the following:

```shell
sudo apt install php7.4-cli
sudo apt install hhvm
```

## Windows

### PHP

1. Go to [https://windows.php.net/downloads/releases/](https://windows.php.net/downloads/releases/)
2. In the right column of the table, click on the link that starts with `php-7.4.##-nts-Win32-vc15-x64.zip` (where `##` can be any two digits) that is furthest down the list.
3. When it downloads, right-click on it and choose `Extract all...`
4. In the dialog box, set `C:\php\` as the output location.
5. Open the Control Panel app
6. Click `System and Security`
7. Click `System`
8. On the left, click `🛡️ Advanced system settings`
9. Click on the `Environment Variables...` button
10. Under `System variables`, find and double-click on the `Path` entry (you may need to scroll to find it)
11. Click `New`
12. Enter `C:\PHP`
13. Press `OK` three times

## Mac

You will also need Homebrew.

### Homebrew

1. Open the Terminal app.
2. Install Homebrew by typing the following in the terminal:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### PHP

1. Open the `Terminal` app
2. Install PHP by typing the following in the terminal:

```bash
brew install php@7.4
```
