## What we followed to deploy a working app in AWS.

https://medium.com/@manishyadavv/how-to-deploy-ruby-on-rails-apps-on-aws-ec2-7ce55bb955fa

We used RVM to install Ruby and Rails

Created the posgresql using the details below. Create an ubuntu database, and create a postures user called ubuntu. Alter the role of the ‘ubuntu’ user so that it can create a database.  In PSQL check the user select * from pg_roles. > Then type: ALTER USER ubuntu createdb;
https://stackoverflow.com/questions/11919391/postgresql-error-fatal-role-username-does-not-exist

Open port 3000 in the security setting of the EC2 instance.

- Clone from git and clone it into a directory in the EC2.
- Then run bundler install
- You will get a lib/pg error message. Google the error and install the package on the command line.
- Then run bin/rails db:create
- Then run bin/rails db:migrate
- Then rails server -b 0.0.0.0
- Whilst that is running. Go to your browser look up your amazon ECw instance, look up the Public DNS and Public IP either one of these put that in your browser and add : 3000 (like you do for localhost:3000) to connect to it directly and run the app.

How to get the server up and running and keep it running in the background:

One way to do this, which even stays connected on ssh is use Screen, which makes a sub terminal that isn't affected by your current console. sudo apt-get install screen Open screen screen Then start rails rails server &. The & just makes it run it the background. To stop it type kill -9 # where # is the number it gives you when you start it.
Press 'Crtl + A' to escape and type screen -r to get back in to the screen terminal.

https://stackoverflow.com/questions/4334403/how-to-start-rails-server-in-background
