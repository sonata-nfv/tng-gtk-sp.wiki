* [Sinatra application](Sinatra-application)
* [Unit tests](Unit-tests)

# Migrations

## Using UUIDs

```shell
$ bundle exec rake db:create_migration NAME=enable_uuid_extension
db/migrate/20180607095741_enable_uuid_extension.rb
```

# Creating a migration

```shell
$ bundle exec rake db:create_migration NAME=create_requests
db/migrate/20180607095856_create_requests.rb
```

This file's content is a default one, like

```ruby
class CreateRequests < ActiveRecord::Migration[5.2]
  def change
  end
end
```
To serve our needs we need the following `requests` table:

```ruby
class CreateRequests < ActiveRecord::Migration[5.2]
  def change
    create_table :requests, id: :uuid  do |t|
      t.timestamps
      t.uuid :uuid, null: false #, default: 'uuid_generate_v4()'
      t.string :status, default: 'NEW'
      t.string :request_type, default: 'CREATE_SERVICE'
      t.uuid :instance_uuid
      t.string :ingresses, :string
      t.string :egresses, :string
      t.datetime :began_at, null: false
      t.string :callback
      t.uuid :customer_uuid
      t.uuid :sla_uuid
    end
    #add_column :requests, :service_uuid, :uuid, default: 'uuid_generate_v4()'
  end
end
```

These fields mean the following:
* `timestamps` just creates fields `created_at` and `updated_at`;
* uuid :uuid, null: false, default: 'uuid_generate_v4()'
* string :status, default: 'NEW'
* string :request_type, default: 'CREATE_SERVICE'
* uuid :instance_uuid
* string :ingresses, :string
* string :egresses, :string
* datetime :began_at, null: false
* string :callback
* uuid :customer_uuid
* uuid :sla_uuid

With this commmand we `migrate` our database:
```shell
$ bundle exec rake db:migrate
```
```shell
$ bundle exec rake db:migrate
== 20180607095856 CreateRequests: reverting ===================================
-- drop_table(:requests, {:id=>:uuid})
   -> 0.0337s
== 20180607095856 CreateRequests: reverted (0.0368s) ==========================

MacBook-Pro-3:tng-gtk-sp jbonnet$ bundle exec rake db:migrate
== 20180607095856 CreateRequests: migrating ===================================
-- create_table(:requests, {:id=>:uuid})
   -> 0.0183s
== 20180607095856 CreateRequests: migrated (0.0191s) ==========================
```
