# Creating a migration

```shell
$ bundle exec rake db:create_migration NAME=create_requests
db/migrate/20180607082909_create_requests.rb
```

This file's content is a default one, like

```ruby
class CreateRequests < ActiveRecord::Migration[5.2]
  def change
  end
end
```
