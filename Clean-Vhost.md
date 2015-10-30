```sh
<VirtualHost *:80>
    ServerName advanced.loc
    ServerAlias www.advanced.loc

    DocumentRoot /media/sf_www/deb7_apache/docs/advanced.loc
    <Directory />
        AllowOverride All
    </Directory>
</VirtualHost>
```