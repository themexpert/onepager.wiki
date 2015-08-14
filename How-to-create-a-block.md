Lets create a dummy block for onepager.

##Folder:
Create `onepager/blocks/Dummy` folder inside your theme.

##Config file:
Create a config.php file inside the `Dummy`. Config file holds all the configurations needed for this block.

```php
<?php

return array(
    'slug' => 'dummy'
);
```

##Things to remember
1. Always add unique prefix before your block slug name. If your name is Arifur Rahman your prefix could be arbd or ar7 or even ar. So if you are creating a block named Dummy its prefix should be arbd-dummy.