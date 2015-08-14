Lets create a dummy block for onepager. (writing in progress..)

###Step 1: create folder:
Create `your-theme/onepager/blocks/Dummy` folder.

###Step 2: create config file:
Create a config.php file inside the `Dummy` folder. Config file holds all the configurations needed for this block.

```php
<?php

return array(
    'slug' => 'dummy' //must be unique, add prefix if necessary
    'name' => 'Dummy' //Could be anything
);
```

###Step 3: create a view file
Create a `view.php` file inside the `Dummy` folder. Write `Hello world` in your `view.php` file.

###Step 4: add block.jpg file
`block.jpg` file should be the screenshot of how the block looks.


##Things to remember
1. Always add unique prefix before your block slug name. If your name is Arifur Rahman your prefix could be arbd or ar7 or even ar. So if you are creating a block named Dummy its prefix should be arbd-dummy.