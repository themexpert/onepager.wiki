Onepager template file location

	.
	├── wp-content/plugins/tx-onepager/
	|   ├── templates
	|   |   |   ├── onepage.php
	
Copy this file inside your theme

	.
	├── wp-content/themes/themename
	|   ├── onepager
	|   |   |   ├── onepage.php
	

The most important parts of this file are these function calls 
- the_content()
- wp_head()
- wp_footer()

As long as you do not remove them you are free to do whatever you wish.