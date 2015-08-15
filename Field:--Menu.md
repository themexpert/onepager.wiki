Menu field is essential tool in Onepager, It bring you all created Menus like primary menu, footer menu and so on. ![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/menu.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

#### Arguments

Name  | Type   | Default | Description
----- | ------ | ------- | ------------------------------------
type  | string | menu    | This Value identifies the field type
name  | string |         | A unique name required to define
label | string |         | Displays as field label
value | int    |         | Page name should in menu name

#### Example Code

```php
array(
      'name'  => 'title', // Required
      'type'  => 'menu',
      'label' => 'Title', // Optional, name will use instead
      'value' => '' //optional
),
```