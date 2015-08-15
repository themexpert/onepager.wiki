The field offers the ability to select image from WordPress media manager with WordPress populated settings.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/image.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

### Arguments

Name  | Type   | Default | Description
----- | ------ | ------- | ------------------------------------
type  | string | image   | This Value identifies the field type
name  | string |         | A unique name required to define
label | string |         | Displays as field label
value | string |         | String that appears as Image input

### Example Code

```php
array(
      'name'  => 'title', // Required
      'type'  => 'image',
      'label' => 'Title', // Optional, name will use instead
      'value' => '' // Default value
),
```