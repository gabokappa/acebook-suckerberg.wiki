## HOW TO CREATE ROUTES THAT DO NOT REQUIRE FORMS

- Building our basic "like a comment/post" did not require us to request data from the user via form. Clicking the 'like' button or link gives us all the information we need to create a like.
- Rails however by default assumes data will need to be captured by a form 

We eventually supported the above use case by building custom routes that do not require a form, though there are probably multiple alternatives. For example, we could have included an hidden form in the posts overview which is the page from which the user initiates a like.

Our solution requires 4 steps
- 0) Set up a feature test (not explained in detail)
- 1) Define a custom route in the route.rb file and link to it in the relevant erb file
- 2) Create up a unit test on the controller
- 2) Configuring the like action controller to create new like objects from this custom route

# Define a custom route

We used rails commands to create a tables for Comments and Likes by running the following commands:
```
resources :likes
get 'likeposts', to: 'likes#create_no_form_posts', as: :likeposts
```

The resources command sets up the standard routes - we used this although we could probably only use custom routes. The second comment sets up the custom route, so the application controller will trigger create_no_form_posts when the server receives a get to '/likeposts. 

In the erb file:
```
 <%= link_to likeposts_path(post_id: post.id) do %>
      <%= Emoji.find_by_alias("+1").raw %>
    <% end %>
```
This creates a link that directs to the likeposts path with the post ID as parameter.



