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