## Finding multiple records in the database table

In order to display multiple comments for a given post, we had to use built in Active Record methods to query the database to return all the comments associated to one particular post. The find and find_by returned one record back, and all would return every single one of them. Had to use .here instead.

```
Comments:
<% @comments = Comment.where(post_id: post.id) %>
```
## Deleting a post with a comment or a like && Deleting a comment with a like

One of the issues we encountered when trying to delete a post that had a comment and/or like or a comment with a like was the PG::ForeignKeyViolation. As our tables have foreign key constraints once a post is associated with a comment or a like it is unable to simply destroy the record. In order to avoid this constraint throwing an error and getting the record deleted we had to implement dependent: :delete_all:

**In the Post model**
```
class Post < ApplicationRecord
  belongs_to :user
  has_many :comments, dependent: :delete_all
  has_many :likes, dependent: :delete_all
end
```
**In the Comment model**

```
class Comment < ApplicationRecord
  belongs_to :user
  belongs_to :post
  has_many :likes, dependent: :delete_all
end
```

**In the User model**

```
class User < ApplicationRecord
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable, :rememberable, :recoverable,
  devise :database_authenticatable, :registerable, :validatable, :timeoutable
  has_many :posts, dependent: :delete_all
  has_many :comments, dependent: :delete_all
  has_many :likes, dependent: :delete_all
end
```

**ALSO**

In the db/schema.rb we add an instruction to the foreign key constraint, that on_delete: :cascade. Like this.

```
 add_foreign_key "comments", "posts", on_delete: :cascade
  add_foreign_key "comments", "users", on_delete: :cascade
  add_foreign_key "likes", "comments", on_delete: :cascade
  add_foreign_key "likes", "posts", on_delete: :cascade
  add_foreign_key "likes", "users", on_delete: :cascade
  add_foreign_key "posts", "users", on_delete: :cascade
```
For further information: https://stackoverflow.com/questions/48739646/pgforeignkeyviolation-error-update-or-delete-on-table-xxx-violates-foreign