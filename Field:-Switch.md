In onepager, we have programmed innumerous options, some of the options runs with boolean value. To deal with the boolean option, we enabled Switch field, so that you can easily switch between true and false based option easily.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/switch.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

### Arguments

Name  | Type    | Default | Description
----- | ------- | ------- | ---------------------------------------------
type  | string  | switch  | This Value identifies the field type
name  | string  |         | A unique name required to define
label | string  |         | Displays as field label
value | boolean |         | boolean that appears as default True or False

### Example Code

```php
array(
      'name' => 'title', // Required
      'type' => 'switch',
      'label' => 'Title', // Optional, name will use instead
      'value' => 'true or false' // Default value
),
```