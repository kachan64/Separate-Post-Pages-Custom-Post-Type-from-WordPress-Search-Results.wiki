### What is this?

### How does it work?
## Getting started:

We will need to create a code for search custom post type:
`add_filter( 'pre_get_posts', 'tgm_io_cpt_search' );
/**
 * This function modifies the main WordPress query to include an array of 
 * post types instead of the default 'post' post type.
 *
 * @param object $query  The original query.
 * @return object $query The amended query.
 */
function tgm_io_cpt_search( $query ) {
	
    if ( $query->is_search ) {
	$query->set( 'post_type', array( 'post', 'movies', 'products', 'portfolio' ) );
    }
    
    return $query;`

Post is your regular posts and movies, products etc are your custom post type which you can define.
Page post type are removed so we don't search pages.

##  Separate posts & custom post type:
Now we needed to separate them so you can give a unique style to custom post type which are separate from regular posts. 
`<?php while (have_posts()) : the_post(); ?>
<?php if ( $post->post_type == 'post' ) { ?>
         **Display Regular Posts**
<?php } elseif ( $post->post_type == 'movies'  { ?>
         **Display Movie Posts**
<?php } else  { ?>
         **Display Other Posts**
<?php else : endif; ?>`

Source:
https://stackoverflow.com/questions/3914846/separate-post-and-pages-from-wordpress-search-results
https://thomasgriffin.io/how-to-include-custom-post-types-in-wordpress-search-results/#targetText=By%20default%2C%20custom%20post%20types,queried%20and%20searched%20by%20WordPress.
