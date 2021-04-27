# Setup a debugging and testing environment

To debug any code you create, you will have to have PHP 7.4 and any version of PostgreSQL. Highly recommended are: any version of Git, and any version of the GitHub CLI, and Composer. A code editor is also nice; I recommend Visual Studio Code.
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

You need to enable support for native Linux apps and install `gnome-keyring`.

#### Enable Linux

1. Open the `Settings` app
2. Find and open `Linux (Beta)` on the sidebar
3. Click `Turn on` under `Linux`
4. Follow the instructions on screen to configure the Linux environment. Accepting the default values should be enough.

#### Install `gnome-keyring`

1. From the apps screen, open `Terminal`. It will be in the folder `Linux apps`
2. Type the following:

```bash
sudo apt-get update
sudo apt-get install -y gnome-keyring
```

## PHP

### Linux

1. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open `Terminal`.
2. Type the following:

```shell
sudo apt install php7.4-cli
sudo apt install hhvm
```

### Mac

1. Open the `Terminal` app
2. Install PHP by typing the following in the terminal:

```bash
brew install php@7.4
```

### Windows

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

### Chromebook

1. From the apps screen, open `Terminal`. It will be in the folder `Linux apps`
2. Type the following:

```shell
sudo apt install php7.4-cli
sudo apt install hhvm
```

## PostgreSQL

### Mac and Windows

1. Go to [https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
2. Download the latest version for your operating system
3. Run the installer. The only thing you should change is the `password for the database superuser`. Do not change anything else.
4. If a Stack Builder setup wizard opens up, you may close it.
5. Open the app `SQL Shell (psql)`. It will be in the folder `Linux apps` on Chromebooks
6. Click enter until you are promoted for a password
7. Enter the password you set during installation
8. Type:

```sql
CREATE DATABASE d8rjlipok0f83m;
CREATE ROLE mknzigyrzqkxrw WITH LOGIN SUPERUSER CREATEDB CREATEROLE INHERIT REPLICATION CONNECTION LIMIT -1 PASSWORD '459aca8d4ee638bbae583732c67b0fff3c015d37ede47f71098ca573446bd8db';
GRANT ALL PRIVILEGES ON DATABASE d8rjlipok0f83m TO mknzigyrzqkxrw;
```

9. Close the shell window
10. [Download and save this file to your computer](https://1drv.ms/u/s!AvT1GWN3wdkGiYRmBTpLXwEjytuiVQ?e=pxKjfY)
11. Open the app `pgAdmin 4`
12. Open the following dropdowns: `🖴 Servers (1)`, `🐘 PostgreSQL 13`, and `🗄️ Databases (2)` in the left sidebar.
13. Right-click on `🗄️ d8rjlipok0f83m`.
14. Select `Restore...`
15. Click the `···` next to `Filename`
16. In the bottom right corner, change the `Format` from `backup` to `sql`
17. Navigate to the saved file and select it
18. Push the `📄 Select` button in the bottom right corner

### Chromebook and Linux

1. [Download and save this file to your computer](https://1drv.ms/u/s!AvT1GWN3wdkGiYRmBTpLXwEjytuiVQ?e=pxKjfY)
2. From the apps screen, open `Terminal`. It will be in the folder `Linux apps`
3. Type

```bash
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install postgresql
sudo -i -u postgres
psql
```

```sql
CREATE DATABASE d8rjlipok0f83m;
CREATE ROLE mknzigyrzqkxrw WITH LOGIN SUPERUSER CREATEDB CREATEROLE INHERIT REPLICATION CONNECTION LIMIT -1 PASSWORD '459aca8d4ee638bbae583732c67b0fff3c015d37ede47f71098ca573446bd8db';
GRANT ALL PRIVILEGES ON DATABASE d8rjlipok0f83m TO mknzigyrzqkxrw;
\q
```

```bash
psql -d d8rjlipok0f83m < "path_to_saved_file"
```

Replace `path_to_saved_file` with the path to the file you saved in step 1.

## Visual Studio Code

While a code editor is not required, it certainly is very helpful! If you are going to install one, install it now to integrate it with Git. I will walk you through installing Visual Studio Code.

### Linux, Mac, and Windows

1. Go to [https://code.visualstudio.com/#alt-downloads](https://code.visualstudio.com/#alt-downloads)
2. Select, download, and run the correct setup wizard for your installation.
3. Open the app `Visual Studio Code`

### Chromebook

1. From the apps screen, open `Terminal`. It will be in the folder `Linux apps`.
2. Type

```bash
dpkg --print-architecture
```

Rember the response for future reference. 3. Go to [https://code.visualstudio.com/#alt-downloads](https://code.visualstudio.com/#alt-downloads) 4. If the response to the last terminal command was `amd64`, then pick the `.deb` and `64 bit` variant of Visual Studio Code. If it was `arm64`, pick the `ARM 64` variant. 5. Run the file downloaded. 6. Open `Visual Studio Code` from your apps screen. It will be in the folder `Linux apps`.

### VSCode Configuation

Here is my reccomended configuration if you would like to help with this project.

@id:aeschli.vscode-css-formatter
@id:HookyQR.beautify
@id:bmewburn.vscode-intelephense-client
@id:olback.es6-css-minify
@id:nhoizey.gremlins
@id:dbaeumer.jshint
@id:felixfbecker.php-intellisense
@id:gruntfuggly.todo-tree
@id:donjayamanne.githistory
@id:github.vscode-pull-request-github
@id:eamodio.gitlens
@id:dbaeumer.jshint
@id:davidanson.vscode-markdownlint
@recommended

@id:persoderlind.vscode-phpcbf
@id:ikappas.phpcs

@id:vscode.typescript-language-features
@id:vscode.css-language-features
@id:vscode.git
@id:vscode.git-ui
@id:vscode.github
@id:vscode.github-authentication
@id:vscode.merge-conflict
@id:vscode.php-language-features
@id:vscode.typescript-language-features
@id:vscode.css
@id:vscode.javascript
@id:vscode.markdown
@id:vscode.php

## Git

### Linux

1. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open Terminal.
2. Type the following:

```bash
apt-get install git
git config --global user.name "github_username"
git config --global user.email "email_address"
```

Replace `github_username` and `email_address` with your username and email address that you use with GitHub.

### Mac

1. Open the Terminal app.
2. Type the following:

```bash
brew install git
git config --global user.name "github_username"
git config --global user.email "email_address"
```

Replace `github_username` and `email_address` with your username and email address that you use with GitHub.

### Windows

1. [Go here](https://git-scm.com/download/win/)
2. Run the installer when it downloads
3. Open any one of the following apps: `Git Bash`, `Command Prompt`, or `Windows PowerShell`
4. Type the following:

```bash
git config --global user.name "github_username"
git config --global user.email "email_address"
```

Replace `github_username` and `email_address` with your username and email address that you use with GitHub.
