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
* `HTTP` code `400` (`Bad Request`), if the `:record_uuid` is mal-formed;
* `HTTP` code `404` (`Not Found`), if the service record is not found.

# Querying several service records
Querying many existing service records can be done using the following command (default values for `DEFAULT_PAGE_SIZE` and `DEFAULT_PAGE_NUMBER` are used):

```shell
$ curl :api_root/records/services/
```

If different default values for the starting page number and the number of records per page are needed, these can be used as query parameters:

```shell
$ curl ":api_root/packages?page_size=20&page_number=2"
```

Note the `""` used around the command, in order for the `shell` used to consider the `&` as part of the command, instead of considering it a background process command.

Expected returned data is:

* `HTTP` code `200` (`Ok`) with an array of service records in the body (`JSON` format), or an empty array (`[]`) if none is found according to the parameters passed;
