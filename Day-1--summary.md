### Accomplished

- Added rubicon and simplecov for code quality review.
- Feature test passing for posts showing in reverse chronological order.
- Feature test passing for posts showing created_at date, in a 'nice' format.

### Areas to work on

- Travis integration. Implemented Travis but still having issues with getting the code to integrate due to an issue Travis has with bundler.

### Learnings

- Familiar with basic Ruby on Rails, it's automatic database setup and some of the behind the scenes functions it does. The set-layout of files and project structure. The way the controllers are used by Ruby.

- Database migration?
- How to implement authentication?

- How to setup a test_database_helper.rb to populate_test_database with a given post. This will need to be modified once we introduce user dependency on this database.

- Still unsure how to create, modify and alter a table through Rails. However manual queries can be done. Useful reading for this:

1) https://guides.rubyonrails.org/active_record_migrations.html
2) https://guides.rubyonrails.org/getting_started.html#creating-a-new-rails-project

- Learnt about Time.now strftime method to display time and date, so we can manipulate what is coming through from the timestamp.

