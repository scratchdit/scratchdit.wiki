# Setup a debugging and testing environment
To debug any code you create, you will have to have PHP 7.4 and any version of PostgreSQL. Highly recommended are: any version of Git, and any version of the GitHub CLI, and Composer. A code editor is also nice; I recommend Visual Studio Code.

Make sure you follow each step in order! If you skip any or go out of order, many commands will not work!

## Install prerequisites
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
1. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open Crosh.
2. Type
```bash
crew install php74
```

## Install PostgreSQL
### Linux, Mac, and Windows
1. Go to [https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
2. Download the latest version for your operating system
3. Run the installer. The only thing you should change is the `password for the database superuser`. Do not change anything else.
4. If a Stack Builder setup wizard opens up, you may close it.
5. Open the app `SQL Shell (psql)`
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
### Chromebook
1. [Download and save this file to your computer](https://1drv.ms/u/s!AvT1GWN3wdkGiYRmBTpLXwEjytuiVQ?e=pxKjfY)
2. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open Crosh.
3. Type
```bash
crew install postgres
pg_ctl -l logfile start
createdb d8rjlipok0f83m
```
```sql
CREATE ROLE mknzigyrzqkxrw WITH LOGIN SUPERUSER CREATEDB CREATEROLE INHERIT REPLICATION CONNECTION LIMIT -1 PASSWORD '459aca8d4ee638bbae583732c67b0fff3c015d37ede47f71098ca573446bd8db';
```
```bash
postgres d8rjlipok0f83m < "path_to_saved_file"
```
Replace `path_to_saved_file` with the path to the file you saved in step 1.

## Install Git
### Linux
1. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open Terminal.
2. Type the following:
```bash
apt-get install git
git config ––global user.name “github_username”
git config ––global user.email “email_address”
```
Replace `github_username` and `email_address` with your username and email address that you use with GitHub.
### Mac
1. Open the Terminal app.
2. Type the following:
```bash
brew install git
git config ––global user.name “github_username”
git config ––global user.email “email_address”
```
Replace `github_username` and `email_address` with your username and email address that you use with GitHub.
### Windows
1. [Go here](https://git-scm.com/download/win/)
2. Run the installer when it downloads
3. Open 
### Chromebook
1. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open Crosh.
2. Type the following:
```bash
crew install git
git config ––global user.name “github_username”
git config ––global user.email “email_address”
```
Replace `github_username` and `email_address` with your username and email address that you use with GitHub.