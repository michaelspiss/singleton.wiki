# Constructors
Generally, singletons don't have constructors like other classes, because they cannot take any arguments.
You can work around this restriction by adding a method called "init()" (or else) and call it after the first instantiation.

The following example requires a storage type to be set. This is done via the init() method.


```php
<?php

class StorageProvider {
    use MichaelSpiss\DesignPatterns\Singleton;

    public function init($type) {
        ...
    }
}

$singleton = StorageProvider::getInstance();
$singleton->init('mysql');
```

When using this package you are able to add a __constructor() method to your class. I decided to allow this, so you can trigger actions on object instantiation. Please keep in mind that your singleton constructor cannot have any arguments! Also, please keep the constructor ```protected``` to deny object instantiation via the ```new``` operator!