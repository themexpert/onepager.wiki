Lets create a dummy block for onepager. (writing in progress..)


	.
	├── wp-content/themes/themename
	|   ├── onepager
	|   |   ├── blocks
	|   |   |   ├── test
	|   |   |   |   ├── config.php
	|   |   |   |   ├── view.php
	|   |   |   |   ├── style.php
	|   |   |   |   ├── block.css
	|   |   |   |   ├── block.jpg


##Configuration file
```php
//config.php
return array(
    'slug' => 'dummy' //must be unique, add prefix if necessary
    'name' => 'Dummy' //Could be anything
);
```

##Things to remember
1. Always add unique prefix before your block slug name. If your name is Arifur Rahman your prefix could be arbd or ar7 or even ar. So if you are creating a block named Dummy its prefix should be arbd-dummy.