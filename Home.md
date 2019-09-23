### What is this?
Imagine you have a website where you use a custom post type to display your movie collection and you want people to search for them. By default Wordpress only search for posts and pages. So we want them to search for movies as well.

### How does it work?
## Getting started:

We will need to create a code for search custom post type:

check functions.php 

Post is your regular posts and movies, products etc are your custom post type which you can define.
Page post type are removed so we don't search pages.
The problem is custom post type in search result becomes regular post layout in search result. So we needed to change that below.

##  Separate posts & custom post type:
Now we needed to separate them so you can give a unique style to custom post type which are separate from regular posts. 

check search.php 

Source:
https://stackoverflow.com/questions/3914846/separate-post-and-pages-from-wordpress-search-results
https://thomasgriffin.io/how-to-include-custom-post-types-in-wordpress-search-results/#targetText=By%20default%2C%20custom%20post%20types,queried%20and%20searched%20by%20WordPress.

## My template don't look right. How to resolve?
You will come across cases where you have 2 div wrappers outside of the loop that defines different layout of your post type.
Example: 
![](https://i.imgur.com/C0qhAJ6.png)
To resolve this, you will need to have 2 while have post. Inside each layout of your choice which is wrapped around by your div wrapper and also if conditions for post types.

- If have posts
-- If post type is
--- Div wrapper #1
---- While have posts
---- End While
--- Close Div Wrapper #1
-- Else if post type is
--- Div wrapper #2
---- While have posts
---- End While
--- Close Div Wrapper #2
-- End if
- End if
