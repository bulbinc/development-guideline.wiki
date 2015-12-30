# Setting

## config/application.rb

example

```ruby
config.generators do |g|
      g.orm :active_record
      g.helper false
      g.assets false
      g.template_engine = :slim
      g.test_framwork :rspec,
        fixture: true,
        view_specs: false,
        helper_specs: false,
        controller_specs: true,
        request_spec: true
      g.fixture_replacement :factory_girl, dir: 'spec/factories'
    end
```

# Flow

## 1. Unit Testing
- model

```rb
$ rake spec:models # bundle exec rspec spec:models
```

## 2. Functional Testing
- controllers # bundle exec rspec spec:models
- mailers

```rb
$ rake spec:controllers # bundle exec rspec spec:controllers
$ rake spec:mailers # bundle exec rspec spec:mailers
```

## 3. Integration Testing
- routing
- requests

```rb
$ rake spec:routing # bundle exec rspec spec:routing
$ rake spec:requests # bundle exec rspec spec:requests
```

## 4. System Testing
- a kind of User test by developer

## 5. Stress Testing
- tba

## 6. Operational Acceptance Testing (User Testing)
- Developers, Clients, and other testers should try to use application and check behaviour.