---
title: Field Type
taxonomy:
  category: docs
---

Fields are great way to enable option handles in an application. Like others, **Onepager** accepts vast array essential field, that you need to make a website loveable. Here are those, have  your eyes on them.

# Text
A text field is a basic text control, accept small of text in any form of user input. When a user indicated that text entry is completed, the text field fires and subsequent event, else pops up with error.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/text.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Arguments

Name        | Type   | Default | Description
----------- | ------ | ------- | -----------------------------------------------------
type        | string | text    | This Value identifies the field type
name        | string |         | A unique name required to define
label       | string |         | Displays as field label
placeholder | string |         | Text to display in the input when no value is present
prepend     | string |         | Add content prefix in the text field
append      | string |         | Add content suffix in the text field
value       | string |         | String that appears in the text input

# Example Code

```php
array(
      'name' => 'title', // Required
      'type' => 'text',
      'label' => 'Title', // Optional, name will use instead
      'placeholder' => 'Your title here', // Optional, name will use instead
      'prepend' => 'Text', // Optional
      'append' => 'Text', // Optional
      'value' => 'Let's make a better website together' // Default
),
```

# Textarea
If you want, your visitors should enter more than single line input, then use Textarea Text fields are used for single-line input whereas but Textarea takes both single and multi line input.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/textarea.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Arguments

Name        | Type   | Default  | Description
----------- | ------ | -------- | -----------------------------------------------------
type        | string | textarea | This Value identifies the field type
name        | string |          | A unique name required to define
label       | string |          | Displays as field label
placeholder | string |          | Text to display in the input when no value is present
value       | string |          | String that appears in the textarea input

## Example Code

```php
array(
      'name'  => 'title', // Required
      'type'  => '‘textarea’',
      'label' => 'Title', // Optional, name will use instead
      'placeholder' => 'Your title here', // Optional, name will use instead
      'value' => 'Let's make a better website together' // Default value
),
```

# Editor
Use text editor field to accept formatted input from user input instead of distorted text box. Editor field in Onepager enables you WYSIWYG editing  capability and interface.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/editor.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Arguments

Name  | Type   | Default | Description
----- | ------ | ------- | --------------------------------------
type  | string | editor  | This Value identifies the field type
name  | string |         | A unique name required to define
label | string |         | Displays as field label
value | string |         | String that appears in the text editor

## Example Code

```php
array(
      'name' => 'title', // Required
      'type' => 'editor',
      'label' => 'Title', // Optional, name will use instead
      'value' => 'Let's make a better website together' // Default value
),
```

# Image
The field offers the ability to select image from WordPress media manager with WordPress populated settings.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/image.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Arguments

Name  | Type   | Default | Description
----- | ------ | ------- | ------------------------------------
type  | string | image   | This Value identifies the field type
name  | string |         | A unique name required to define
label | string |         | Displays as field label
value | string |         | String that appears as Image input

## Example Code

```php
array(
      'name'  => 'title', // Required
      'type'  => 'image',
      'label' => 'Title', // Optional, name will use instead
      'value' => '' // Default value
),
```

# Icon
We have developed an Opensource icon picker to lessen the effort of developers. In onepager Icon field type enable the picker, that allow you to select fontawesome icons with essential size variation.  

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/icon.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Arguments

Name  | Type   | Default | Description
----- | ------ | ------- | ------------------------------------
type  | string | icon    | This Value identifies the field type
name  | string |         | A unique name required to define
label | string |         | Displays as field label
value | string |         | String that appears as Icon input

## Example Code

```php
array(
      'name' => 'title', // Required
      'type' => 'icon',
      'label' => 'Title', // Optional, name will use instead
      'value' => 'Let's make a better website together' // Default value
),
```

# Media
Media field simultaneously allows you to pick font and images with separate button. Icon button will open the icon pick, and image will open your WordPress media to select image with default wordpress settings.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/media.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Arguments

Name  | Type   | Default | Description
----- | ------ | ------- | -------------------------------------------
type  | string | icon    | This Value identifies the field type
name  | string |         | A unique name required to define
label | string |         | Displays as field label
value | string |         | String that appears as Icon and image input

## Example Code

```php
array(
      'name' => 'title', // Required
      'type' => 'icon',
      'label' => 'Title', // Optional, name will use instead
      'value' => 'Let's make a better website together' // Default value
),
```

# Select
The select field allows to display numerous setting option in drop-down, so that developers can easily select their desire option quickly.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/select.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Arguments

Name   | Type   | Default | Description
------ | ------ | ------- | ---------------------------------------------
type   | string | select  | This Value identifies the field type
name   | string |         | A unique name required to define
label  | string |         | Displays as field label
value  | string |         | String that appears as default selected input
Option | array  |         | All set of option should be serialized here

## Example Code

```php
array(
      'name' => 'title', // Required
      'type' => 'select',
      'label' => 'Title', // Optional, name will use instead
      'value' => 'Value from option' // Default value
       'options'  => array(
        '0'           => 'None',
        'fadeIn'      => 'Fade',
        'fadeInLeft'  => 'Slide Left',
        'fadeInRight' => 'Slide Right',
        'fadeInUp'    => 'Slide Up',
        'fadeInDown'  => 'Slide Down',
      )
),
```

# Switch
In onepager, we have programmed innumerous options, some of the options runs with boolean value. To deal with the boolean option, we enabled Switch field, so that you can easily switch between true and false based option easily.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/switch.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Arguments

Name  | Type    | Default | Description
----- | ------- | ------- | ---------------------------------------------
type  | string  | switch  | This Value identifies the field type
name  | string  |         | A unique name required to define
label | string  |         | Displays as field label
value | boolean |         | boolean that appears as default True or False

## Example Code

```php
array(
      'name' => 'title', // Required
      'type' => 'switch',
      'label' => 'Title', // Optional, name will use instead
      'value' => 'true or false' // Default value
),
```

# Repeater
Repeater is the another time saver in Onepager. It gives you power to repeat group content and single content simultaneously.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/repeater-g.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Group Repeater
Group repeater repeats the group content

## Arguments

Name  | Type   | Default  | Description
----- | ------ | -------- | ---------------------------------------------
type  | string | repeater | This Value identifies the field type
name  | string |          | A unique name required to define
label | string |          | Displays as field label
field | array  |          | fields should be a list of groups of controls

## Example Code

```php
array(
      'name'    => 'slider', // Required
      'type'    => 'repeater',
      'label'   => 'Slider', // Optional, name will use instead
      'fields'  => array(
          //repeat group
          array(
            array("name"=>"slider_image", "type"=>"image"),
            array("name"=>"slider_title"),
            //add as many controls as you wish of any type but a repeater
          ),
      )
),
```

## Multiple preset repeat groups:
You can add multiple preset repeat groups

```php
array(
      'name'    => 'slider', // Required
      'type'    => 'repeater',
      'label'   => 'Slider', // Optional, name will use instead
      'fields'  => array(
          //A repeat group
          array(
            array("name"=>"slider_image", "type"=>"image", "value"=>"http://example.com/slider1.jpg"),
            array("name"=>"slider_title", "value"=>"Slider 1 title"),
          ),
          //Another repeat group
          array(
            array("name"=>"slider_image", "type"=>"image", "value"=>"http://example.com/slider2.jpg"),
            array("name"=>"slider_title", "value"=>"Slider 2 title"),
          ),
      )
),
```

## Single Repeater
Single repeater repeats the single specific content.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/repeater-s.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

## Arguments

Name  | Type   | Default  | Description
----- | ------ | -------- | -------------------------------------
type  | string | repeater | This Value identifies the field type
name  | string |          | A unique name required to define
label | string |          | Displays as field label
value | array  |          | value should be a value list in array

## Example Code

```php
array(
      'name'  => 'title', // Required
      'type'  => 'text', // This can be of any type but repeater
      'label' => 'Title', // Optional, name will use instead
      'value' => array() // This makes a control single repeatable
),
```

## Multiple preset in single repeater:
You can add multiple preset in single repeater

```php
array(
      'name'  => 'title', // Required
      'type'  => 'repeater',
      'label' => 'Title', // Optional, name will use instead
      'value' => array("value 1", "value 2")
),
```

## Divider
In Onepager comes with innumerous setting. To make every setting separate from subsequent another, use divider field.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/divider.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

### Arguments

Name  | Type   | Default | Description
----- | ------ | ------- | ------------------------------------
type  | string | divider | This Value identifies the field type
label | string |         | Displays as field label

### Example Code

```php
array(
      'type'  => 'divider',
      'label' => 'Title'
),
```

### Color Picker
Colorpicker in Onepager is a new way to take control over the color on onepager-enabled theme.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/colorpicker.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

### Arguments

Name  | Type   | Default  | Description
----- | ------ | -------- | ----------------------------------------------------------
type  | string | repeater | This Value identifies the field type
name  | string |          | A unique name required to define
label | string |          | Displays as field label
value | string |          | The value should be HEX/RGB/RGBE value

### Example Code

```php
array(
      'name'  => 'title', // Required
      'type'  => 'colorpicker',
      'label' => 'Title', // Optional, name will use instead
      'value' => "" //optional
),
```

## WordPress Specific
OnePager basically makes you one page website in WordPress. When you are dealing with WordPress, you must need to deal with WordPress Pages, Menus and Category. So, In Onepager we've bottled them in fields, have a look on them.

### Category
Category field gives you access to comprehend WordPress categories in Onepager, so that you can show category specify post easily. ![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/category.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

#### Arguments

Name  | Type   | Default  | Description
----- | ------ | -------- | ------------------------------------------------
type  | string | category | This Value identifies the field type
name  | string |          | A unique name required to define
label | string |          | Displays as field label
value | int    |          | The value should be category id

#### Example Code

```php
array(
      'name'  => 'title', // Required
      'type'  => 'category',
      'label' => 'Title', // Optional, name will use instead
      'value' => 'categroy id'
),
```

### Menu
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

### Page
Sometime you need show page in sidebar or somewhere else in you website, In one page you will have the facility, you can incorporate all WordPress page. ![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/page.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

#### Arguments

Name  | Type   | Default | Description
----- | ------ | ------- | ------------------------------------
type  | string | page    | This Value identifies the field type
name  | string |         | A unique name required to define
label | string |         | Displays as field label
value | int    |         | The value should WordPress page id

#### Example Code

```php
array(
      'name' => 'title', // Required
      'type' => 'page',
      'label' => 'Title', // Optional, name will use instead
      'value' => '' //optional
),
```
