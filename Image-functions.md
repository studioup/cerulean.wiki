Cerulean has some function to speed up your work with images:

***

`<?php  get_the_post_thumbnail_src( $post_id, $size ) ?>`

this function will act like wordpress `native get_the_post_thumbnail()` but it will return only the uri of the image 

`$post_id `is` $post->ID` by default;  
`$size` is `full` by default;



***

`<?php  the_post_thumbnail_src( $post_id, $size ) ?>`

this function will act like `get_the_post_thumbnail_src()` but it will also print the uri of the image 

`$post_id `is` $post->ID` by default;  
`$size` is `full` by default;


***


`<?php  get_image_src_from_id( $id, $size ) ?>`

this function will act like wordpress native `wp_get_attachment_image_src()` but it will return only the uri of the image 

`$id `is mandatory;  
`$size` is `full` by default;

***


`<?php  the_image_src_from_id( $id, $size ) ?>`

this function will act like `get_image_src_from_id()` but it will also print the the uri of the image 

`$id `is mandatory;  
`$size` is `full` by default;


***


`<?php  get_field_img( $field, $size ) ?>`

this function is available only if you have Advanced Custom Field installed and it's meant to return the uri of an image given the field name and an optional size

`$field `is mandatory;  
`$size` is `full` by default;

***


`<?php  the_field_img( $field, $size ) ?>`

this function is available only if you have Advanced Custom Field installed it's the same of `get_field_img()` but it will also print the image uri

`$field `is mandatory;  
`$size` is `full` by default;

***


`<?php  get_sub_field_img( $field, $size ) ?>`

this function is available only if you have Advanced Custom Field installed and it's meant to return the uri of an image given the sub field name(inside a repeat field) and an optional size

`$field `is mandatory;  
`$size` is `full` by default;

***


`<?php  the_sub_field_img( $field, $size ) ?>`

this function is available only if you have Advanced Custom Field installed it's the same of `get_sub_field_img()` but it will also print the image uri

`$field `is mandatory;  
`$size` is `full` by default;