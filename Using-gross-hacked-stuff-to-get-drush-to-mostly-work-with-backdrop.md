Ideally if we can get the alternate Boot class magic into Drush 7 with some additions to specify version handling and other very Drupally things we could run drush on backdrop with just the custom Boot class and preflight flies. 
See: https://github.com/drush-ops/drush/issues/342

However, until that glorious day of deliverance you can use this sloppy hacked up mess to get most of drush working with Backdrop. This is based on the work Greg Anderson has been doing to reorganize the preflight and boot. 

Here are the required hacks and some notes about why people shouldnt try this at home
https://github.com/pirog/drush/commit/5c3099a66d7b86d61333fb4f70288fd86b5cdf24
https://github.com/pirog/drush/commit/c5b78b35abda2779591be62019bf270a18b1da92

The easiest way to get this working is to just install Backdrop with the Kalabox2 CLI which will get all your things up and running. However, the documentation on how to do this is currently for a previous version so i would recommend not doing that until Wed, Feb 25 when the 0.3.0 release is scheduled. 

To do this the old school way 
```
git clone --depth 1 --branch backdrush https://github.com/pirog/drush.git /usr/local/src/backdrush
ln -s /usr/local/src/backdrush/drush /usr/local/bin/backdrush
chmod +x /usr/local/bin/backdrush
cd /usr/local/src/backdrush && composer install --no-dev
```

You will also want to grab the 4 Boot class files from https://github.com/kalabox/kalabox-app-examples/tree/master/backdrop/config/drush

```
BackdropBoot.php
backdrop.drush.inc
command.inc
bootstrap.inc
```

And drop them in a directory that drush scans for command files like `~/.drush`. You will also probably want to run `backdrush cc drush` to update your command files with the new bootclasses. 

`backdrush pm-list` in your backdrop site and hopefully you see something like this

```
 Package         Name                            Type    Status         Version 
 Administration  Administration bar (admin_bar)  Module  Enabled        1.0.3   
 Administration  Contextual Links (contextual)   Module  Enabled        1.0.3   
 Appearance      Color (color)                   Module  Enabled        1.0.3   
 Categorization  Taxonomy (taxonomy)             Module  Enabled        1.0.3   
 Comments        Comment (comment)               Module  Enabled        1.0.3   
 Development     Configuration manager (config)  Module  Enabled        1.0.3   
 Development     Database Logging (dblog)        Module  Enabled        1.0.3   
 Development     Syslog (syslog)                 Module  Not installed  1.0.3   
 Development     Testing (simpletest)            Module  Not installed  1.0.3   
 Development     Update Manager (update)         Module  Enabled        1.0.3   
 Fields          Field SQL Storage               Module  Enabled        1.0.3   
                 (field_sql_storage)                                            
 Fields          Field UI (field_ui)             Module  Enabled        1.0.3   
 Fields          File (file)                     Module  Enabled        1.0.3   
 Fields          Image (image)                   Module  Enabled        1.0.3   
 Fields          List (list)                     Module  Enabled        1.0.3   
 Fields          Number (number)                 Module  Enabled        1.0.3   
 Fields          Options (options)               Module  Enabled        1.0.3   
 Fields          Text (text)                     Module  Enabled        1.0.3   
 Flags           Flag (flag)                     Module  Not installed  7.x-3.5 
 Flags           Flag actions (flag_actions)     Module  Not installed  7.x-3.5 
 Flags           Flag Bookmark (flag_bookmark)   Module  Not installed  7.x-3.5 
 Layout          Block (block)                   Module  Enabled        1.0.3   
 Layout          Layout (layout)                 Module  Enabled        1.0.3   
 Search          Search (search)                 Module  Enabled        1.0.3   
 System          Book (book)                     Module  Not installed  1.0.3   
 System          Contact (contact)               Module  Not installed  1.0.3   
 System          Entity (entity)                 Module  Enabled        1.0.3   
 System          Field (field)                   Module  Enabled        1.0.3   
 System          Filter (filter)                 Module  Enabled        1.0.3   
 System          Menu (menu)                     Module  Enabled        1.0.3   
 System          Node (node)                     Module  Enabled        1.0.3   
 System          Path (path)                     Module  Enabled        1.0.3   
 System          System (system)                 Module  Enabled        1.0.3   
 System          User (user)                     Module  Enabled        1.0.3   
 Translation     Content Translation             Module  Not installed  1.0.3   
                 (translation)                                                  
 Translation     Language (language)             Module  Not installed  1.0.3   
 Translation     Locale (locale)                 Module  Not installed  1.0.3   
 Views           Views (views)                   Module  Enabled        1.0.3   
 Views           Views UI (views_ui)             Module  Enabled        1.0.3   
 Other           Bartik (bartik)                 Theme   Enabled        1.0.3   
 Other           Seven (seven)                   Theme   Enabled        1.0.3   
```

And yes i did download the Drupal 7 flag module. 

BIG CAVEAT is i've only run this on KBOX2 so YMMV with the above.