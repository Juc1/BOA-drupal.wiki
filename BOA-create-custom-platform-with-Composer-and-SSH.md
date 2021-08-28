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

**Example of a composer.json with installer paths adjusted for BOA:**
```
{
    "name": "drupal/recommended-project",
    "description": "Project template for Drupal 9 projects with a relocated document root",
    "type": "project",
    "license": "GPL-2.0-or-later",
    "homepage": "https://www.drupal.org/project/drupal",
    "support": {
        "docs": "https://www.drupal.org/docs/user_guide/en/index.html",
        "chat": "https://www.drupal.org/node/314178"
  },
    "repositories": {
    "drupal": {
    "type": "composer",
    "url": "https://packages.drupal.org/8"
     },
     "asset-packagist": {
     "type": "composer",
     "url": "https://asset-packagist.org"
     }
     },
    "require": {
        "cweagans/composer-patches": "~1.0",
        "composer/installers": "^1.9",
        "drupal/core-composer-scaffold": "^9.2",
        "drupal/core-project-message": "^9.2",
        "drupal/core-recommended": "^9.2",
        "drupal/admin_toolbar": "^3.0.1",  
        "drupal/antibot": "^1.4",       
        "drupal/audiofield": "^1.10",
        "drupal/avatars": "^1.1",        
        "drupal/backup_migrate": "^5.0.1"
    },
    "require-dev": {
        "drupal/core-dev": "^9.2"
    },
    "conflict": {
        "drupal/drupal": "*"
    },
    "minimum-stability": "dev",
    "prefer-stable": true,
    "config": {
        "sort-packages": true
    },
    "extra": {
        "drupal-scaffold": {
            "locations": {
                "web-root": "./"
            }
        },
        "installer-paths": {
            "core": ["type:drupal-core"],
            "libraries/{$name}": ["type:drupal-library"],
            "modules/contrib/{$name}": ["type:drupal-module"],
            "profiles/contrib/{$name}": ["type:drupal-profile"],
            "themes/contrib/{$name}": ["type:drupal-theme"],
            "drush/Commands/contrib/{$name}": ["type:drupal-drush"],
            "modules/custom/{$name}": ["type:drupal-custom-module"],
            "profiles/custom/{$name}": ["type:drupal-custom-profile"],
            "themes/custom/{$name}": ["type:drupal-custom-theme"]
        },
        "patches": {
            "drupal/core": {
                "Workaround for Call to a member function in layout builder https://www.drupal.org/project/drupal/issues/2985882": "https://www.drupal.org/files/issues/2020-04-08/2985882-field-85.patch"
            }
        },   
        "drupal-core-project-message": {
            "include-keys": ["homepage", "support"],
            "post-create-project-cmd-message": [
                "<bg=blue;fg=white>                                                         </>",
                "<bg=blue;fg=white>  Congratulations, you’ve installed the Drupal codebase  </>",
                "<bg=blue;fg=white>  from the drupal/recommended-project template!          </>",
                "<bg=blue;fg=white>                                                         </>",
                "",
                "<bg=yellow;fg=black>Next steps</>:",

                "  * Install the site: https://www.drupal.org/docs/8/install",
                "  * Read the user guide: https://www.drupal.org/docs/user_guide/en/index.html",
                "  * Get support: https://www.drupal.org/support",
                "  * Get involved with the Drupal community:",
                "      https://www.drupal.org/getting-involved",
                "  * Remove the plugin that prints this message:",
                "      composer remove drupal/core-project-message"
            ]
        }
    }
}
```
**Run the composer file:**

`o1.ftp@aldgate:~/static/platforms/924-270821$ composer install`

Composer working:

![composer](https://i.imgur.com/2VNVuQr.jpg)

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
