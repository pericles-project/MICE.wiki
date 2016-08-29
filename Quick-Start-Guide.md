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
```
composer install
```

## Build & development

Run gulp to execute automated tasks
```
gulp
```

## Exploring the Graphical User Interface

The MICE UI is presented in the following screenshot:

![MICE UI](https://github.com/pericles-project/MICE/blob/master/public/images/mice_UI.png)

1. Info box showing whether the given change is expected to have an impact on the ecosystem or not.
2. The "Change description" panel presents a list of operations that the given change needs to perform.
3. The "Dependency graph" panel presents a graph visualization of the changed resource and it's related entities, showing which of them may be impacted by the change and which not.
4. The "Legend" panel provides explanations regarding the entities that appear on the graph.
5. The "View graph" button allows the user to view the dependency graph for any of the operations listed in the "Change description" area.
6. Buttons to expand all / collapse all nodes appearing on the graph.
7. Buttons to accept or reject the change.
