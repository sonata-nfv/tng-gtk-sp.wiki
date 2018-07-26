This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-gtk-sp`](https://github.com/sonata-nfv/tng-gtk-sp) module.

# Context
Records are stored in the [Repository](https://github.com/sonata-nfv/tng-rep) where are created on each service (or function, see [Function records queries](function-records-queries)) instantiation.

# Querying a specific service record
We may query a specific service record by executing the command:

```shell
$ curl :api_root/records/services/:record_uuid
```

Expected returned data is:

* `HTTP` code `200` (`Ok`) if the service record with the given UUID is found, with the service record in the body (JSON format);
* `HTTP` code `404` (`Not Found`), if the service record is not found.

# Querying several service records

```shell
$ http pre-int-sp-ath.5gtango.eu:32002/api/v3/records/services
```