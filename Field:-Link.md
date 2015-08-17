A Link field with text, url and target.

![alt text](http://docs.getonepager.com/user/pages/02.blocks/02.field/text.png "Logo Title Text 1")<p style="text-align:center">Preview</p>

### Arguments

Name        | Type   | Default | Description
----------- | ------ | ------- | -----------------------------------------------------
type        | string | text    | This Value identifies the field type
name        | string |         | A unique name required to define
label       | string |         | Displays as field label
placeholder | string |         | Text to display in the input when no value is present
text        | string |         | Link text inside a tag 
target      | boolean|  false  | true: opens links in new window, false: current window
url         | string |         | should be a url with http://

### Example Code

```php
array(
      'name' => 'title', // Required
      'type' => 'link',
      'label' => 'Title', // Optional, name will use instead
      'placeholder' => 'Your title here', // Optional, name will use instead
      'url'=> '', // optional
      'target'=> false, // optional 
      'text'=> '' // optional
),
```

### Usage

```html
<a href="$contents['link']['url']" target="<?php $contents['link']['target']? '_blank':''?>"><?php $contents['link']['text']?></a>
```