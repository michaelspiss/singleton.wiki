# Singleton
A trait to implement the Singleton design pattern without any dependencies.

## Installation

```
$ composer require michaelspiss/singleton
```

# Basic Usage
One line is enough to turn a class into a singleton:

```php
<?php

class StorageProvider {
    
    use MichaelSpiss\DesignPatterns\Singleton;
    
    ...
}
```

To retrieve the singleton instance, simply call
```php
$singleton = StorageProvider::getInstance();
```

## Read more
There really isn't much left to say, but if you want to know more about [constructors for singletons](https://github.com/michaelspiss/singleton/wiki/constructors) or
[forbidden actions](https://github.com/michaelspiss/singleton/wiki/forbidden-actions) you should check out the wiki!

## PHP Requirements
* PHP >= 5.4