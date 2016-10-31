Add to Gemfile:
```ruby
gem 'rails_workflow'
```
and run 
```bash
$ bundle install
```
Add to your config/application.rb
```ruby
require 'rails_workflow'
```

Mount engine to /workflow routes:
```ruby
Rails.application.routes.draw do
...
  mount RailsWorkflow::Engine => '/workflow', as: 'workflow'
...
end
```ruby

Generate all models:

```bash
$ rails generate rails_workflow:install
$ bundle exec rake db:migrate
```