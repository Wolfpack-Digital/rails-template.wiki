### What is foreman
- [foreman](https://github.com/ddollar/foreman) is a gem used to manage and run several processes required by your application
- it manages procfile-based applications

### Installation

```
gem install foreman
```

- create a `Procfile.dev` file in the root of your application.
- add a list of processes for your application. eg:
```
web: bin/rails server -p 3000
webpacker: bin/webpack-dev-server
sidekiq: bundle exec sidekiq
```
- link the Procfile.dev to foreman by creating a `.foreman` file in the root of your project and type the following:
```
procfile: Procfile.dev
```

#### Note
- you could just create a `Procfile` and list your processes there and get rid of the `.foreman` file but this will conflict with `Procfile` for heroku for example
- this is a nice way to create a Procfile just for foreman

### Usage
```
foreman start
```

### Common issues
#### Byebug
- there is an is a problem with byebug and foreman that your keyboard input is not echoed back into the terminal, which means that you can't see what you type
- the fix that woked for me was to create an initializer in `config/initializers/byebug.rb` and type the following code
```ruby
if Rails.env.development? || Rails.env.test?
  require 'byebug/core'

  Byebug.wait_connection = true
end
```
- you could just add the content from the if block in `development.rb` and `test.rb` but I like to keep the environment files for rails config as much as possible

#### Pry
- I haven't tested this with pry, but if there is the same issue, [remote-pry](https://github.com/Mon-Ouie/pry-remote) should fix it

### Demo 
#### Byebug demo
![byebug demo](https://media.giphy.com/media/e5RG0IUHqMAPigBKKq/giphy.gif)

