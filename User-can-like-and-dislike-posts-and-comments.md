We created a class Likecontroller child of ApplicationController and defined the public methods: 
1. new
2. create
3. create_no_form_posts
4. create_no_form_comments
5. index

and the private method: post_params.

We installed the Gemfile 'gemoji' and chose the 'thumbsup' one for posts and the 'metal' one for comments.

In user_can_like_posts_spec.rb and in user_can_like_comments_spec.rb we built unit tests.

We used a posts_helper to write a module with likes_all_posts and likes_all_comments methods, which we called inside the method 'index', in the file posts_controller.rb.

Eventually, we wrote the HTML for them in posts/index.html.erb.

Also the routes.rb file has been updated with the new get and resources.


