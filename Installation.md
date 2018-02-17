* Extract the downloaded archive into Roundcube’s plugin directory `<roundcube>/plugins/` and rename it to `storage`.
* copy config.inc.php.dist to `config.inc.php`
* change `$config['storage_basepath']` in this config.inc.php to the root path for elFinder. This defines, where the root for the filemanager starts. Use the variable %u for the Roundcube username.
* Activate the plugin in /config/config.inc.php in the way that you add it to the active plugins array, like `$config['plugins'] = array('storage');`