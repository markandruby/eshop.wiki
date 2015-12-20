1. install rvm
`curl -L https://get.rvm.io | bash -s stable`
`source ~/.rvm/scripts/rvm`
1. install rails
`rvm list known`
`rvm install ruby-head`
1. install solidus
`git clone git://github.com/solidusio/solidus.git`
`cd solidus`
`bundle install`
1. generate sandbox
`bundle exec rake sandbox`
1. run
`rails s`
1. view
http://localhost:3000/