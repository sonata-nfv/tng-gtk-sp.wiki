The current module is a [Sinatra application](http://sinatrarb.com/), which relies on a `.ru` (`rackup`) configuration file such as the following one:

```ruby
require 'sinatra/base'
require './controllers/application_controller.rb'
require './controllers/requests_controller.rb'
require './controllers/pings_controller.rb'
require './controllers/root_controller.rb'
require './controllers/services_controller.rb'
require './controllers/functions_controller.rb'
require './models/request'
Dir.glob('./services/*.rb').each { |file| require file }
map('/requests')  { run RequestsController } 
map('/functions') { run FunctionsController } 
map('/services')  { run ServicesController } 
map('/pings')     { run PingsController }
map('/')          { run RootController }
```

We have named our `rackup` configuration file `config.ru`, whicj allows us to start the service by issuing the folowing command:

```shell
$ DATABASE_URL=postgresql://postgres:sonatatest@localhost:5432/gatekeeper CATALOGUE_URL=http://pre-int-sp-ath.5gtango.eu:4011/catalogues/api/v2 bundle exec rackup
```