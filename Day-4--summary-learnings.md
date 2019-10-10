After receiving the set of new features from the client, we began setting up the tables in the databases

## HOW TO CREATE A TABLE IN RAILS

We used rails commands to create a tables for Comments and Likes by running the following commands:
```
rails generate model Comment message:string
```
- Rails automatically creates model and controller. It also automatically inserts columns in the tables in the databases for ids, created_at, and updated_at timestamps.

The columns in the databases can be modified in the schema.rb

After the above command is run. I need to go into my bin/rails file and add #!/usr/bin/env ruby to the top.

Then run:
- rake db:migrate
- rake db:create
- And run rspec to create the table in the test environment

If there are any issues try running bin/rails db:migrate
bin/rails db:create

### To link user_id and post_id to columns in the the comments table in the database: 

```
$rails generate migration AddUserRefToComments user:references
$rails generate migration AddPostRefToComments post:references
```


```
class User < ApplicationRecord
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable, :rememberable, :recoverable,
  devise :database_authenticatable, :registerable, :validatable, :timeoutable
  has_many :posts
  has_many :comments
end
```
**config/routes.rb**
```
rRails.application.routes.draw do
  devise_for :user, controllers: { sessions: 'users/sessions' }
  # For details on the DSL available within this file, see http://guides.rubyonrails.org/routing.html

  # root to: "home#index"
  #index"
  authenticated :user do
    root 'home#index', as: 'authenticated_root'
  end
  devise_scope :user do
    root 'devise/sessions#new'
  end

  resources :posts
    resources :comments

end

```
**app/models/post.rb**

```
class Post < ApplicationRecord
  belongs_to :user
  has_many :comments
end
```
**app/models/comment.rb**
```
class Comment < ApplicationRecord
  belongs_to :user
  belongs_to :post
end
```
**app/models/user.rb**
```
class User < ApplicationRecord
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable, :rememberable, :recoverable,
  devise :database_authenticatable, :registerable, :validatable, :timeoutable
  has_many :posts
  has_many :comments
end
```

### Views and Controller
As the creating a new comment object is actioned in the Post index.html view, we needed to find a way to pass the Post ID to the CommentsController Comments.new method and Comments.create. In order to that we added this to the new.htlm.erb in order to pass the @post_id value from Comment.new, when it is invoked in the Posts index. 

```
<%= form.hidden_field :post_test, :value => @post.id %>
```

The entire code looked like this:
```
<%= form_for @comment do |form| %>
  <%= form.label :message %>
  <%= form.text_area :message %>
<%= form.hidden_field :post_test, :value => @post.id %>
  <%= form.submit "Submit" %>
<% end %>
```

Further reading and refereces
https://stackoverflow.com/questions/34757168/ruby-on-rails-adding-comments-to-post

