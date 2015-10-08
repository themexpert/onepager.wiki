You can find the default onepager template inside `tx-onepager/app/views/onepage.php`. Copy this file inside your theme so it looks like `my-theme/onepager/onepage.php`.

	.
	├── wp-content/plugins/tx-onepager/
	|   ├── templates
	|   |   |   ├── onepage.php
	
	.
	├── wp-content/themes/themename
	|   ├── onepager
	|   |   |   ├── onepage.php

The most important parts of this file is the 
-while loop
-wp_head
-wp_footer

As long as you do not remove them you are free to do whatever you wish.