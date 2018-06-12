```shell
$ DATABASE_URL=postgres://localhost:5432/gatekeeper bundle exec rspec spec/controllers/pings_controller_spec.rb
```

```shell
$ CATALOGUE_URL=http://example.com/catalogue  DATABASE_URL=postgresql://postgres:sonatatest@localhost:5432/gatekeeper bundle exec rspec spec/services/fetch_nsd_service_spec.rb
```