Lets create a test block for onepager. (writing in progress..)


	.
	├── wp-content/themes/themename
	|   ├── onepager
	|   |   ├── blocks
	|   |   |   ├── test
	|   |   |   |   ├── config.php
	|   |   |   |   ├── view.php
	|   |   |   |   ├── style.php
	|   |   |   |   ├── block.css
	|   |   |   |   ├── block.js
	|   |   |   |   ├── block.jpg


##Configuration file
```php
//config.php
return array(
    'slug' => 'nt-test' //must be unique, add prefix if necessary
    'name' => 'NT Test' //Could be anything,
    'groups' => array('block-category-1', 'block-category-2'),
    'assets' => function($blockRootUrl){
    	Onepager::addScript('nt-test', $blockRootUrl."/block.js");
    },

    'contents'=>array(
    	array(
    		'name'=>'title', 
    		'label'=> 'Title',
    		'type'='text', 
    		'value'=>'Hello world', 
    		'placeholder'=>'Some title'
    	),
    	array(
    		'name'=>'description', 
    		'label'=> 'Description',
    		'type'='editor', 
    		'value'=>'lorem ipsum dolor emmet', 
    		'placeholder'=>'Some description'
    	)
    )
);
```
###slug (string)
No two slug of two blocks can be same. So make sure you prefix your name with your block slug. For example if your name is Robert make your block slug `rt-test`

###name (string)
Name of your slug appears on the block image. The name should represt its behaviour. Again prefix your block with your name. For example if its Robert make your block name `RT Test`

###groups (array)
`Groups` is an array. The block can fall under these categories

```php
'groups'=> array(
	"navbars",
	"headers",
	"contents",
	"portfolios",
	"teams",
	"testimonials",
	"blogs",
	"sliders",
	"pricings",
	"footers"
)
```

or you are free to write your own catgories.

###assets (anonymous function)
You can add assets to your blocks. Follow [this article](https://github.com/themexpert/onepager/wiki/How-to-add-js-css-to-a-block)  for in depth assets loading information.

#contents (array of fields)
Contents should be only text contents of a block. No settings or style information should be preset on `contents` array. You can add as much fields as you want. Find the list of fields available [in this article](https://github.com/themexpert/onepager/wiki/Field-Types). 

Text

- Text
- Textarea
- Select
- Editor
- Switch
- Link
- Repeatable Fields

Repeater Group

- Repeater Single

Media

- Color Picker
- Media
- Image
- Icon
- Help

Help

- Divider
- Note

WordPress Specific

- Category
- Menu
- Page

Conditional Fields

- Switch Conditional