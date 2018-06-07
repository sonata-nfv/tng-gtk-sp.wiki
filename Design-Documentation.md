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
    enable_extension 'uuid-ossp'
    create_table :requests, id: :uuid  do |t|
      t.timestamps
      t.uuid :uuid, null: false, default: 'uuid_generate_v4()'
      t.string :status, default: 'NEW'
      t.string :request_type, default: 'CREATE_SERVICE'
      t.uuid :instance_uuid
      t.string :ingress, :string
      t.string :egress, :string
      t.datetime :began_at, null: false
      t.string :callback
    end
  end
end
```

These fields mean the following:
* `timestamps` just creates fields `created_at` and `updated_at`;
* uuid :uuid, null: false, default: 'uuid_generate_v4()'
* string :status, default: 'NEW'
* string :request_type, default: 'CREATE_SERVICE'
* uuid :instance_uuid
* string :ingress, :string
* string :egress, :string
* datetime :began_at, null: false
* string :callback

With this commmand we `migrate` our database:
```shell
$ bundle exec rake db:migrate
```
```shell
$ bundle exec rake db:migrate
== 20180607095741 EnableUuidExtension: migrating ==============================
-- enable_extension("uuid-ossp")
   -> 0.0377s
-- enable_extension("pgcrypto")
   -> 0.0129s
== 20180607095741 EnableUuidExtension: migrated (0.0680s) =====================

== 20180607095856 CreateRequests: migrating ===================================
-- create_table(:requests, {:id=>:uuid})
   -> 0.0069s
== 20180607095856 CreateRequests: migrated (0.0071s) ==========================
```
