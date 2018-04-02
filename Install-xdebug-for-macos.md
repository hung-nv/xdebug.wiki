1. Download [xdebug-2.4.0.tgz](http://xdebug.org/files/xdebug-2.4.0.tgz)

2. Unpack the downloaded file
`cd ~/Downloads`
`tar -xvzf xdebug-2.4.0.tgz`
`cd xdebug-2.4.0`
`run phpize`

`# example output`
`Configuring for:`
`PHP Api Version:         20131106`
`Zend Module Api No:      20131226`
`Zend Extension Api No:   220131226`

3. Configure with XAMPP php-config.
`./configure --enable-xdebug --with-php-config=/Applications/XAMPP/xamppfiles/bin/php-config`
`make`

4. In the Tailored Installation Instructions from xdebug.org, locate the step after make that contains the cp command and paths for copying the xdebug.so extension file into XAMPP, for example,
`cp modules/xdebug.so /Applications/XAMPP/xamppfiles/lib/php/extensions/no-debug-non-zts-20131226`

5. Edit /Applications/XAMPP/xamppfiles/etc/php.ini
After “;zend_extension”
Add the zend_extension setting from the xdebug.org instructions, for example:
`zend_extension=/Applications/XAMPP/xamppfiles/lib/php/extensions/no-debug-non-zts-20131226/xdebug.so`

If not xdebug.so, run "sudo pecl install xdebug" to install

6. Additionally, add these xdebug configuration settings in php.ini after the zend_extension setting:
`xdebug.remote_enable=1`
`xdebug.remote_handler=dbgp`
`xdebug.remote_host=localhost`
`xdebug.remote_autostart = 1`
`xdebug.remote_port=9000`
`xdebug.show_local_vars=1`
`xdebug.remote_log=/Applications/XAMPP/logs/xdebug.log`

;---------------------------------
; uncomment these dev environment
; specific settings as needed
;---------------------------------
;xdebug.idekey = "netbeans-xdebug"
;xdebug.idekey = "sublime.xdebug"

;some pages in your Drupal site will not work default = 100
;xdebug.max_nesting_level=256

Optional – for development only
Find “max_execution_time” and set to unlimited:
max_execution_time=0