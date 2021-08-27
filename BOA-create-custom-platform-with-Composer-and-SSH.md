```
Using username "root".
Authenticating with public key "rsa-key-080120"
Linux aldgate.rasp-berry.co.uk 4.9.0-16-amd64 #1 SMP Debian 4.9.272-2 (2021-07-19) x86_64

Barracuda System managed by Skynet Agent v.BOA-4.1.4-dev welcomes you aboard

You have new mail.
```

**Switch user to o1:**

`$ su -s /bin/bash - o1.ftp`

For the user o1 custom platforms can be in /data/disk/o1/static/platforms

```
o1.ftp@aldgate:~$ ls
backups  clients  platforms  static  users
o1.ftp@aldgate:~$ cd static
o1.ftp@aldgate:~/static$ ls
EMPTY.txt  control  o1.id_rsa.pub  platforms  trash
o1.ftp@aldgate:~/static$ cd platforms
```
**Create a new directory for your platform:**

`o1.ftp@aldgate:~/static/platforms$ mkdir 924-270821`

**Add composer.json to your directory:**
```o1.ftp@aldgate:~/static/platforms$ cd 924-270821
o1.ftp@aldgate:~/static/platforms/924-270821$ li
composer.json
o1.ftp@aldgate:~/static/platforms/924-270821$
```

Example of a composer.json with paths adjusted for BOA =

https://github.com/Juc1/BOA-drupal922-250721/blob/main/composer.json

**Run the composer file:**

`o1.ftp@aldgate:~/static/platforms/924-270821$ composer install`

**After a successful install, the platform directory should look like this:**

```
o1.ftp@aldgate:~/static/platforms/924-270821$ ls -a
.              .eslintrc.json  README.md      example.gitignore  sites
..             .gitattributes  autoload.php   index.php          themes
.csslintrc     .ht.router.php  composer.json  modules            update.php
.editorconfig  .htaccess       composer.lock  profiles           vendor
.eslintignore  INSTALL.txt     core           robots.txt         web.config
o1.ftp@aldgate:~/static/platforms/924-270821$`
```

In Aegir, hit Platforms / Add platform.

Give a name and the path to your new platform directory and hit "Save":

![aegir](https://i.imgur.com/POeh82q.jpg)

Green indicates that the Add Platform task has run successfully and is ready to "add site"

![aegir](https://i.imgur.com/Jhop5UA.jpg)
