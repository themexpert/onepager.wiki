Any field type can depend on a switch.

### Example Code
If a `show_sub_title` is switched on the `sub_title` field will be visible.

```php
array('name' => 'title','type' => 'text'),
array('name' => 'show_sub_title','type' => 'switch', value=>false),
array('name' => 'sub_title', 'type' => 'text', 'depends'=>'show_sub_title'),
),
```
