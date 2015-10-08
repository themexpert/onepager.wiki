Lets create a block named my-content

	.
	├── wp-content/themes/themename
	|   ├── onepager
	|   |   ├── blocks
	|   |   |   ├── custom-block
	|   |   |   |   ├── config.php
	|   |   |   |   ├── view.php
	|   |   |   |   ├── style.php
	|   |   |   |   ├── block.css
	|   |   |   |   ├── assets
	|   |   |   |   |   ├── style.css
	|   |   |   |   |   ├── script.js


In this block the `block.css` file will be loaded automatically when the block is used inside a page. But the assets/style.css and assets/script.js will not be loaded automatically so they will need to be loaded manually in config.php file.


So we will create a new `assets` key inside config file and define an anonymous function. T


```php
return array(
...
'assets' => function( $url ){

}
);
```

