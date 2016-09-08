cd aytm

git checkout production
git pull 
docker login (Also needs only 1 time, then will store in your local settings.)
./dock pull
./dock init (use only if you need to setup in the default state database. You can loose all changes.)
./dock run
./dock shell
bundle exec rake db:migrate
exit

git checkout new_subscriptions
git pull
docker login (Also needs only 1 time, then will store in your local settings.)
./dock pull
./dock init (Needs only one time. Use only if you need to setup in the default state database. You can loose all changes.)
./dock run
./dock shell
bundle exec rake db:migrate
bundle exec rake subscriptions:all ( needs only one time, it initializes the database subscription data)
exit


* How to activate your user on the localhost

```
./dock shell
cd /app
bundle exec rails c
User.last
OR
User.last.code_activation
```
Be sure that is the right user 
Copy and paste your code activation

* How to make admin user
```
./dock shell
cd /app
bundle exec rails c
User.where(:email => "...").first.has_super_role!(:admin) (if you are on new_subscriptions)
User.where(:email => "...").first.has_role!(:admin) (if you are on production)
```
Don't forget to input your user email instead of "..."


