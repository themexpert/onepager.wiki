In block config.php

```php
return array(
...
'assets' => function( $url ){
   Onepager::addStyle('blog-1', $url . '/style.css');
}
...
)
```