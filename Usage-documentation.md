Welcome to the Usage Documentation wiki page of the [`tng-gtk-sp`](https://github.com/sonata-nfv/tng-gtk-sp) repository.

This component's API is documented in a [Swagger 2.0 file](https://github.com/sonata-nfv/tng-gtk-sp/blob/master/doc/swagger.json). The current version does not support any form of authentication, since it is supposed to work with the [API Gateway](https://github.com/sonata-nfv/tng-api-gtw/) component in fron of it.

We are using the [`sinatra`](http://sinatrarb.com/) way of representing `URL` parameters, i.e., `:api_root`, `:record_uuid`, etc.

For your convenience, this page is just the entry point to the remaining usage documentation pages.

* [Service records queries](service-records-queries);
* [Function records queries](function-records-queries);
* [Service instantiation or termination](service-instantiation-or-termination) ([old version](requests-management));
* [Slice instantiation or termination](slice-instantiation-or-termination);
* [Service scaling out or in](service-scaling-out-or-in);
* [Service licensing](Service-licenses);
* [Other endpoints](other-endpoints).