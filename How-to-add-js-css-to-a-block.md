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




```php
return array(
...
'assets' => function( $url ){
   Onepager::addStyle('blog-1', $url . '/style.css');
}
);
```