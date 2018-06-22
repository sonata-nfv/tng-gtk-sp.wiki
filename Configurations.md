This wiki page details the configuration options.

# Infrastructures
At the moment of writing, configuring infrastructures is only about configuring VIMs and WIMs, but this may change in the future, with (e.g.) the configuration of another Service Platform.

## VIMs and WIMs
Data about which VIMs and WIMs are available to the Service Platform are hidden deep on the Infrastructure Abstraction layer. This data is available asynchronously.

See issue [sonata-nfv/tng-gtk-sp#56].

## How do VIMs relate to WIMs?
VIMs and WIMs have a many-to-many relationship. For example, in a **star** topology, the WIM connects to all the VIMs.
 
## Endpoints

VIMs:
* `POST`, `GET`, `OPTIONS` `/configurations/infrastructures/vims/requests(/:request_id)?`
* `POST`, `GET`, `PUT`, `DELETE`, `OPTIONS` `/configurations/vims(/:vim_id)?`
* `POST`, `GET`, `PUT`, `DELETE`, `OPTIONS` `/configurations/vims/:vim_id/wims(/:wim_id)?`

WIMs:
* `POST`, `GET`, `OPTIONS` `/configurations/wims/requests(/:request_id)?`
* `POST`, `GET`, `PUT`, `DELETE`, `OPTIONS` `/configurations/wims(/:wim_id)?`
* `POST`, `GET`, `PUT`, `DELETE`, `OPTIONS` `/configurations/wims/:wim_id/vims(/:vim_id)?`

## Infrastructure requests

```shell
$ bundle exec rake db:create_migration NAME=create_infrastructure_requests
db/migrate/20180621144446_create_infrastructure_requests.rb
```