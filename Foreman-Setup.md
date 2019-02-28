### What is foreman
- foreman is a gem used to manage and run several processes required by your application
- it manages procfile-based applications

### Installation

```
gem install foreman
```

### Usage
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