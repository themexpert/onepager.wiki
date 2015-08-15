<div id="body-inner">
<h1>Field Type</h1>
<p>
	</p><p>Fields are great way to enable option handles in an application. Like others, <strong>Onepager</strong> accepts vast array essential field, that you need to make a website loveable. Here are those, have  your eyes on them.</p>
<h3>Text</h3>
<p>A text field is a basic text control, accept small of text in any form of user input. When a user indicated that text entry is completed, the text field fires and subsequent event, else pops up with error. </p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/text.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>text</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>placeholder</td>
<td>string</td>
<td></td>
<td>Text to display in the input when no value is present</td>
</tr>
<tr>
<td>prepend</td>
<td>string</td>
<td></td>
<td>Add content prefix in the text feild</td>
</tr>
<tr>
<td>append</td>
<td>string</td>
<td></td>
<td>Add content suffix in the text feild</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>String that appears in the text input</td>
</tr>
</tbody>
</table>
<h3>Exmple Code</h3>
<pre><code>
array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'text', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'placeholder' =&gt; 'Your title here', // Optional, name will use instead
      'prepend' =&gt; 'Text', // Optional
      'append' =&gt; 'Text', // Optional
      'value' =&gt; 'Let's make a better website together' // Default value
    ),
</code></pre>
<h3>Textarea</h3>
<p>If you want, your visitors should enter more than single line input, then use Textarea Text fields are used for single-line input whereas but Textarea takes both single and multi line input. </p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/textarea.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>textarea</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>placeholder</td>
<td>string</td>
<td></td>
<td>Text to display in the input when no value is present</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>String that appears in the textarea input</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>
array(
      'name'=&gt;'title', // Required
      'type' =&gt; '‘textarea’', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'placeholder' =&gt; 'Your title here', // Optional, name will use instead
      'value' =&gt; 'Let's make a better website together' // Default value
    ),
</code></pre>
<h3>Editor</h3>
<p>Use text editor field to accept formatted input from user input instead of distorted text box. Editor field in Onepager enables you WYSIWYG editing  capability and interface.</p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/editor.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>editor</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>String that appears in the text editor</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>
array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'editor', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; 'Let's make a better website together' // Default value
    ),
</code></pre>
<h3>Image</h3>
<p>The field offers the ability to select image from WordPress media manager with WordPress populated settings. </p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/image.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>image</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>String that appears as Image input</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; ''image'', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; 'Let's make a better website together' // Default value
    ),
</code></pre>
<h3>Icon</h3>
<p>We have developed an Opensource icon picker to lessen the effort of developers. In onepager Icon field type enable the picker, that allow you to select fontawesome icons with essential size variation.  </p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/icon.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>icon</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>String that appears as Icon input</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'icon', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; 'Let's make a better website together' // Default value
    ),
</code></pre>
<h3>Media</h3>
<p>Media field simultaneously allows you to pick font and images with separate button. Icon button will open the icon pick, and image will open your WordPress media to select image with default wordpress settings.    </p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/media.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>icon</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>String that appears as Icon and image input</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'icon', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; 'Let's make a better website together' // Default value
    ),
</code></pre>
<h3>Select</h3>
<p>The select field allows to display numerous setting option in drop-down, so that developers can easily select their desire option quickly.</p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/select.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>select</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>String that appears as default selected input</td>
</tr>
<tr>
<td>Option</td>
<td>array</td>
<td></td>
<td>All set of option should be serialized here</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'select', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; 'Value from option' // Default value
       'options'  =&gt; array(
        '0'           =&gt; 'None',
        'fadeIn'      =&gt; 'Fade',
        'fadeInLeft'  =&gt; 'Slide Left',
        'fadeInRight' =&gt; 'Slide Right',
        'fadeInUp'    =&gt; 'Slide Up',
        'fadeInDown'  =&gt; 'Slide Down',
      )
    ),
</code></pre>
<h3>Switch</h3>
<p>In onepager, we have programmed innumerous options, some of the options runs with boolean value. To deal with the boolean option, we enabled Switch field, so that you can easily switch between true and false based option easily. </p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/switch.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>switch</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>boolean</td>
<td></td>
<td>boolean that appears as default True or False</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'switch', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; 'true or false' // Default value
    ),
</code></pre>
<h3>Repeater</h3>
<p>Repeater is the another time saver in Onepager. It gives you power to repeat group content and single content simultaneously. </p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/repeater-g.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Group Repeater</h4>
<p>Group repeater repeats the group content</p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>repeater</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>field</td>
<td>array</td>
<td></td>
<td>fields should be listed in array</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'repeater', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'fields' =&gt; array(
                  array(array()),
                  array(array())
                  )
    ),
</code></pre>
<h4>Single Repeater</h4>
<p>Single repeater repeats the single specific content.</p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/repeater-s.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>repeater</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>array</td>
<td></td>
<td>fields should be listed in array</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'repeater', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; array()
    ),
</code></pre>
<h2>Divider</h2>
<p>In Onepager comes with innumerous setting. To make every setting separate from subsequent another, use divider field.</p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/divider.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>divider</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(

      'type' =&gt; 'divider', 
      'label' =&gt; 'Title' // Optional, name will use instead

    ),
</code></pre>
<h4>Color Picker</h4>
<p>Colorpicker in Onepager is a new way to take control over the color on onepager-enabled theme. </p>
<p><img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/colorpicker.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>repeater</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>The value should define in HEX value, RGBE value and so on</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'colorpicker', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; array()
    ),
</code></pre>
<h2>WordPress Specific</h2>
<p>OnePager basically makes you one page website in WordPress. When you are dealing with WordPress, you must need to deal with WordPress Pages, Menus and Category. So, In Onepager we’ve bottled them in fields, have a look on them.</p>
<h3>Category</h3>
<p>Category field gives you access to comprehend WordPress categories in Onepager, so that you can show category specify post easily.
<img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/category.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>category</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>The value should define in default category name</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'category', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; 'categroy name'
    ),
</code></pre>
<h3>Menu</h3>
<p>Menu field is essential tool in Onepager, It bring you all created Menus like primary menu, footer menu and so on.
<img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/menu.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>menu</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>Page name should in menu name</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'menu', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; 'Default menu name'
    ),
</code></pre>
<h3>Page</h3>
<p>Sometime you need show page in sidebar or somewhere else in you website, In one page you will have the facility, you can incorporate all WordPress page.
<img style="" title="Logo Title Text 1" alt="alt text" src="http://docs.getonepager.com/user/pages/02.blocks/02.field/page.png?f2784e19"></p><p style="text-align:center">Preview</p><p></p>
<h4>Arguments</h4>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>type</td>
<td>string</td>
<td>page</td>
<td>This Value identifies the field type</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td></td>
<td>A unique name required to define</td>
</tr>
<tr>
<td>label</td>
<td>string</td>
<td></td>
<td>Displays as field label</td>
</tr>
<tr>
<td>value</td>
<td>string</td>
<td></td>
<td>The value should define in WordPRess page name</td>
</tr>
</tbody>
</table>
<h4>Example Code</h4>
<pre><code>array(
      'name'=&gt;'title', // Required
      'type' =&gt; 'page', 
      'label' =&gt; 'Title', // Optional, name will use instead
      'value' =&gt; 'default page you can define'
    ),
</code></pre>
<p></p>
</div>