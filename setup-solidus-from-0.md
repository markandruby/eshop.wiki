1. install rvm
`curl -L https://get.rvm.io | bash -s stable`
`source ~/.rvm/scripts/rvm`
2. install rails 
`rvm list known`
`rvm install ruby-head`
3. install solidus
`git clone git://github.com/solidusio/solidus.git`
`cd solidus`
`bundle install`
4. generate sandbox
`bundle exec rake sandbox`
5. run
`rails s`
6. view
http://localhost:3000/