To host the API you will need a domain name and a proper hosting with access to databases all properly set up. Don't worry too much about the DB part for now, I'll add all the needed queries to create the tables you are going to need.

First, this API has a few dependencies, mainly [Simple HTML DOM](http://simplehtmldom.sourceforge.net/) for the parsing of SteamGifts HTML pages, and [Slim](https://www.slimframework.com/) for the routes and parsing of the incoming requests and responses of the API. I'll explain how to install both.

## How to install Simple HTML DOM

For Simple HTML DOM is easy, just download the lastest version from their Sourceforge page, which is linked on the main page, or if you don't want to do all the clicking, [here](https://sourceforge.net/projects/simplehtmldom/files/simplehtmldom/1.5/simplehtmldom_1_5.zip/download). That should download you a `zip` file with multiple things, you are just going to need the `php` file included, the rest are miscellaneous thing like the documentation you can find on their page, and example and such.

## How to install Slim

Now, Slim is going to be a little harder, I tried searching around, but installing Slim manually doesn't seem to be recommended, mainly because it has some dependencies, and there's barely any documentation on how to do it that way, all are a few Stack Overflow posts of older version, which I highly doubt work anymore.

Which is why I'm going to provide a `zip` file of my current installation of Slim and all the needed dependencies for it so you can just skip doing it yourself. However, I'll still explain how to do it manually in case someone wants to do it that way. To just download the file and not worry about it, download the [Slim.zip file on the packages folder from the repository](https://github.com/Sighery/steamgifts-api/raw/master/packages/Slim.zip). You just need to unpack it, add inside the `SlimProj` the `app` and `public` folders from the repository and you would almost be good to go.

If you are going to do it manually, then, as recommended on their main page, you are going to need [Composer](https://getcomposer.org/). Follow the instructions on Composer's page on how to install. Can't talk about Windows, but installing it on Debian Linux was pretty straightforward, just had to follow the instructions noted there (make sure you have PHP installed first though!)

After you've got Composer ready [just run this command](https://www.slimframework.com/docs/start/installation.html#how-to-install-slim) as shown on the Slim documentation and that will install Slim and all its required dependencies. Congratulations, with this you have Slim ready to go. I would recommend putting all the Slim and such files inside a folder called `SlimProj` since that's how I keep all my stuff, but it's not needed, if you don't you'll just have to change a few lines of some stuff to correctly reflect the path.

## Set up the database

If you have [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) installed, you can take a look at the `mwb` file on the `dbschema` directory of the repository. That file contains the schema of the DB nicely shown with all the connections and foreing keys the API will be using when running. You can also check the image on the same folder in case you don't have MySQL Workbench installed but still want to take a look at what the tables are and what columns do they have.

If you have a shared or dedicating hosting, you'll probably have MySQL available to use. Creating a new database varies widely depending on the hosting provider, so you'll have to Google around a bit or refer to their documentation to learn how to create one if you don't know how, shouldn't be particularly hard to do. You'll be asked to create an user to access the DB, please remember the username and password you picked since you'll be needing that information later. Also, remember the DB name you picked as well!

Now, assuming you have the DB created, you'll need to run these queries to create the different tables:

```
CREATE TABLE IF NOT EXISTS `GameTitles` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `game_type` tinyint(1) unsigned DEFAULT NULL,
  `game_id` int(10) unsigned DEFAULT NULL,
  `game_title` varchar(150) CHARACTER SET utf8 DEFAULT NULL,
  `unavailable` tinyint(1) NOT NULL DEFAULT 0,
  `last_checked` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `game_id` (`game_id`)
);

CREATE TABLE IF NOT EXISTS `SGGamesFree` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `gametitles_id` int(10) unsigned DEFAULT NULL,
  `is_free` tinyint(1) DEFAULT NULL,
  `last_checked` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `gametitles_id` (`gametitles_id`)
);

CREATE TABLE IF NOT EXISTS `IUsers` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `steamid64` bigint(20) unsigned DEFAULT NULL,
  `nickname` varchar(30) CHARACTER SET utf8 DEFAULT NULL,
  `role` tinyint(3) unsigned DEFAULT NULL,
  `last_online` int(10) unsigned DEFAULT NULL,
  `registered` int(10) unsigned DEFAULT NULL,
  `comments` int(11) DEFAULT NULL,
  `gibs_entered` int(11) DEFAULT NULL,
  `gifts_won` int(11) DEFAULT NULL,
  `gifts_won_value` float DEFAULT NULL,
  `gifts_sent` int(11) DEFAULT NULL,
  `gifts_sent_value` float DEFAULT NULL,
  `gifts_awaiting_feedback` int(11) DEFAULT NULL,
  `gifts_not_sent` int(11) DEFAULT NULL,
  `contributor_level` float DEFAULT NULL,
  `suspension_type` tinyint(3) unsigned DEFAULT NULL,
  `suspension_end_time` int(10) unsigned DEFAULT NULL,
  `unavailable` tinyint(3) unsigned NOT NULL DEFAULT '0',
  `last_checked` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `steamid64` (`steamid64`),
  KEY `nickname` (`nickname`)
);

CREATE TABLE IF NOT EXISTS `IGiveaways` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `ended` tinyint(1) NOT NULL DEFAULT '0',
  `deleted` tinyint(1) NOT NULL DEFAULT '0',
  `deleted_reason` tinyint(3) unsigned DEFAULT NULL,
  `deleted_time` int(10) unsigned DEFAULT NULL,
  `blacklisted` tinyint(1) NOT NULL DEFAULT '0',
  `not_whitelisted` tinyint(1) NOT NULL DEFAULT '0',
  `not_region` tinyint(1) NOT NULL DEFAULT '0',
  `region` tinyint(3) unsigned DEFAULT NULL,
  `not_groups` tinyint(1) NOT NULL DEFAULT '0',
  `not_wl_groups` tinyint(1) NOT NULL DEFAULT '0',
  `giv_id` varchar(5) NOT NULL,
  `iusers_id` int(10) unsigned DEFAULT NULL,
  `giv_type` tinyint(3) unsigned DEFAULT NULL,
  `level` tinyint(3) unsigned DEFAULT NULL,
  `copies` int(10) unsigned DEFAULT NULL,
  `points` int(10) unsigned DEFAULT NULL,
  `gametitles_id` int(10) unsigned DEFAULT NULL,
  `not_steam_game` varchar(200) CHARACTER SET utf8 DEFAULT NULL,
  `created_time` int(10) unsigned DEFAULT NULL,
  `starting_time` int(10) unsigned DEFAULT NULL,
  `ending_time` int(10) unsigned DEFAULT NULL,
  `comments` int(10) unsigned DEFAULT NULL,
  `entries` int(10) unsigned DEFAULT NULL,
  `description` mediumtext CHARACTER SET utf8,
  `unavailable` tinyint(1) NOT NULL DEFAULT '0',
  `last_checked` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `giv_id` (`giv_id`)
);
```

## Setting up the PHP files for the API and needed private files

The API needs a few private files to work. Don't worry, they are just a few lines of code, you'll just need to replace a few things and you will be good to go.

Let's start with the database connection file. I'm using PDO for all the connections to the DB since it allows to connect to other DBs rather than just MySQL and has a cleaner syntax, at least for me, than mysqli. Basically, go to your `app/steamgifts/` directory and create the following file `dbconn.php`:

```
<?php
$db = new PDO('mysql:host=REPLACE_WITH_YOUR_HOST;port=REPLACE_WITH_YOUR_PORT;dbname=REPLACE_WITH_YOUR_DB_NAME', 'REPLACE_WITH_YOUR_USERNAME', 'REPLACE_WITH_YOUR_PASSWORD', array(PDO::ATTR_EMULATE_PREPARES => false));
$db->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
```

You'll need to replace all the bits that have *REPLACE* on them. If you are not too sure of what your host and port is, you should be able to find that information either on your hosting's documentation, or should be provided to you in some way. For instance, my current hosting allows using PHPMyAdmin, which makes a connection to the MySQL databases and allow you to manage them in a GUI, and on the top of the window it says the host and port it's using for the connection, the `dbconn.php` will use the same host and port. The host will most likely be *127.0.0.1* and the port in my case is *3306*.

Once you have that, you'll only need one more thing, to create a `ini` file on `app/steamgifts/` as well, with SG's PHPSESSID cookie so that the API uses your own cookie for the requests. The file will be called `private.ini` and will have the following syntax:

```
sg_sighery_phpsessid=REPLACE_WITH_PHPSESSID_COOKIE
```

In the future the name of the key, `sg_sighery_phpsessid` will change to correctly reflect that it isn't my PHPSESSID that is being used when you host your own version of the API. Once you have both of those files you are pretty much ready to go, one last thing is including the Simple HTML DOM library as well.

Right now my current filesystem on the hosting looks like this:

```
Root:
    .htaccess
    libraries:
        simple_html_dom.php
    SlimProj:
        vendor (with all the Slim and dependencies inside)
        public:
            index.php
        app:
            steamgifts:
                IUsers.php
                IGiveaways.php
                Interactions.php
                private.ini
                dbconn.php
                utilities.php
```

I recommend you follow this same filesystem, but if you don't, check the `index.php` file to modify the routes to the multiple `app/steamgifts/` php files, and the route to the Simple HTML DOM library. Also the `.htaccess` file in case you are interested in having URL rewriting like I do on my own hosting, the current file is set up to work with my filesystem, but if you change it on yours you will need to modify it a bit for that feature to work as well. You'll need to do also modify these two things if you just rename folders, so they correctly reflect the path.