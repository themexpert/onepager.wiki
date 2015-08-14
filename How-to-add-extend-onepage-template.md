#How to add/extend onepage template
Onepager uses a custom page template for rendering Onepager pages. You can add/extend onepager templates to open new possiblities. Like addding a default sidebar, header, footer.

##Option 1:
You can find the default onepage template in `wponepager/app/views/onepage.php`. Copy this file inside your theme so it looks like `my-theme/onepager/onepager.php`.

The most important parts of this file is the while loop, `wp_head` and `wp_footer`. As long as you do not remove them you are free to do whatever you wish.

##Option 2:
Create any custom page template file that starts with `op-` will be considered as a onepager template. You can select this template from WordPress page editor.