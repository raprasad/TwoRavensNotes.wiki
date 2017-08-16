## 1st run mac

- mac apache install (via brew): https://getgrav.org/blog/macos-sierra-apache-multiple-php-versions

- edit conf file
    ```
    atom /usr/local/etc/apache2/2.4/ # open httpd.conf
    ```

- apache restart:
    ```
    sudo apachectl -k restart
    ```