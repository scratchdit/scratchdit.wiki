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
9. Enter an administrator's password
10. Click on the `Environment Variables...` button
11. Under `System variables`, find and double-click on the `Path` entry (you may need to scroll to find it)
12. Click `New`
13. Enter `C:\PHP`
14. Press `OK` three times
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
5. Open the app `pgAdmin 4`
6. Set a password
7. On the left panel, open the `🖴 Servers` dropdown.
8. Right-click on the `🐘 PostgreSQL 13` dropdown and select `Create` then `Login/Group Role...`
9. On the `General` tab, set `Name` to `mknzigyrzqkxrw`
10. On the `Definition` tab, set `Password` to `459aca8d4ee638bbae583732c67b0fff3c015d37ede47f71098ca573446bd8db`
11. On the `Privileges` tab, tick all the checkboxes
12. Click `💾 Save`
13. Right-click on the `🐘 PostgreSQL 13` dropdown and select `Create` then `Database...`
14. On the `General` tab, set `Database` to `d8rjlipok0f83m`
17. Click `💾 Save` 
18. Open the `🐘 PostgreSQL 13` dropdown, then the `🗄️ Databases` dropdown.
19. [Download and save this file to your computer](https://1drv.ms/u/s!AvT1GWN3wdkGiYRmBTpLXwEjytuiVQ?e=pxKjfY)
20. Back on pgAdmin 4, right-click on `d8rjlipok0f83m` in the left sidebar.
21. Select `Restore...`
22. Click the `···` next to `Filename`
23. In the bottom right corner, change the `Format` from `backup` to `sql`
24. Navigate to the saved file and select it
25. Push the `📄 Select` button in the bottom right corner
### Chromebook
1. Press the `Ctrl`, `Alt`, and `T` keys simultaneously to open Crosh.
2. Type
```bash
crew install postgres
```