## Requirements
* PHP >= 5.5.9, with the following extensions enabled: OpenSSL, Mbstring, Tokenizer
* Web Server e.g. Apache, Nginx
* [Composer](https://getcomposer.org/) for dependency management
* [Gulp](http://gulpjs.com/) for running automated tasks

## Installation
Add virtual host on your web server, e.g. for Apache:

```
<VirtualHost *:{portNo}>
    DocumentRoot "{projectRootPath}/public"
    <Directory "{projectRootPath}/public">
        AllowOverride All
        Order allow,deny
        Allow from all
    </Directory>
</VirtualHost>
```

Install composer packages

    composer install

## Build & development

Use `gulp` command to run automated tasks