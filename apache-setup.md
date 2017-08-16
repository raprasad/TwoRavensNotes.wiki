## 1st run mac

- mac apache install (via brew): https://getgrav.org/blog/macos-sierra-apache-multiple-php-versions
  - may just switch to ubuntu for sanity

- edit conf file
    ```
    atom /usr/local/etc/apache2/2.4/ # open httpd.conf
    ```

- apache restart:
    ```
    sudo apachectl -k restart
    ```

## refs:

- download rapache: http://rapache.net/downloads.html
- OS X 10.11 (2016): http://weinerjm.github.io/rapache-mac-os-x/
- build script (2011): https://github.com/tregoning/RApache-Installer/blob/master/install-rapache.sh
- instructions (2010): http://worldofrcraft.blogspot.com/2010/08/installing-rapache-on-mac-os-x-snow.html

###

- install R via brew:

  - src: https://apple.stackexchange.com/questions/121401/how-do-i-install-r-on-os-x-using-homebrew

    ```
    brew tap caskroom/cask
    brew install r
    brew install r-gui
    brew linkapps r-gui  # creates symlinks in /Applications
    open /Applications/R.app  # or via Applications menu
    ```