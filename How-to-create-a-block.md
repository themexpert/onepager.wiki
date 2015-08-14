Lets create a dummy block for onepager.

##Step 1: create folder:
Create `onepager/blocks/Dummy` folder inside your theme.

##Step 2: create config file:
Create a config.php file inside the `Dummy`. Config file holds all the configurations needed for this block.

```php
<?php

return array(
    'slug' => 'dummy' //must be unique, add prefix if necessary
    'name' => 'Dummy' //Could be anything
);
```

##Things to remember
1. Always add unique prefix before your block slug name. If your name is Arifur Rahman your prefix could be arbd or ar7 or even ar. So if you are creating a block named Dummy its prefix should be arbd-dummy.