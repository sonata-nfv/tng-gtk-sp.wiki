This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-gtk-sp`](https://github.com/sonata-nfv/tng-gtk-sp) module.

# Context
Requests are made to the SP to make a service (or other entity in the future) evolve in its life-cycle.

Due to the asynchronous nature of the [MANO](https://github.com/sonata-nfv/son-mano-framework) and of the VIMs/WIMs used by it, **requesting** a change is also an asynchronous process.

The complete process is shown in the next two figures (Figures 5.7 and 5.8 from the [D2.2 Architecture Design](http://5gtango.eu/documents/D22_v1.pdf) project deliverable).

<p align="center"><img src="https://github.com/sonata-nfv/tng-gtk-common/wiki/images/Fig5-7_Service_instantiation_I.png" /></p>

<p align="center"><img src="https://github.com/sonata-nfv/tng-gtk-common/wiki/images/Fig5-8_Service_instantiation_II.png" /></p>

# Creating a request
A request is created by `POST`ing a service (descriptor) UUID using the command:
```shell
$ curl -H 'content-type:application/json' :api_root/requests -d '{"service_uuid":":service_uuid"}'
```

# Querying a specific function record
We may query a specific function record by executing the command:

```shell
$ curl :api_root/records/functions/:record_uuid
```

Expected returned data is:

* `HTTP` code `200` (`Ok`) if the function record with the given UUID is found, with the function record in the body (JSON format);
* `HTTP` code `400` (`Bad Request`), if the `:record_uuid` is mal-formed;
* `HTTP` code `404` (`Not Found`), if the function record is not found.

# Querying several function records
Querying many existing function records can be done using the following command (default values for `DEFAULT_PAGE_SIZE` and `DEFAULT_PAGE_NUMBER` are used):

```shell
$ curl :api_root/records/functions/
```

If different default values for the starting page number and the number of records per page are needed, these can be used as query parameters:

```shell
$ curl ":api_root/packages?page_size=20&page_number=2"
```

Note the `""` used around the command, in order for the `shell` used to consider the `&` as part of the command, instead of considering it a background process command.

Expected returned data is:

* `HTTP` code `200` (`Ok`) with an array of function records in the body (`JSON` format), or an empty array (`[]`) if none is found according to the parameters passed;

---

```shell
$ http POST pre-int-sp-ath.5gtango.eu:32002/api/v3/requests uuid=e543ca9b-c95c-41cd-8b0c-5cbf5511a60e egresses=[] ingresses=[] blacklist=[]
```
```
{
        "began_at": "2018-06-19T12:29:14.820Z", 
        "blacklist": null, 
        "callback": null, 
        "created_at": "2018-06-19T12:29:14.866Z", 
        "customer_uuid": null, 
        "egresses": null, 
        "id": "b235b429-052d-483d-9da6-d01f6bf0d09e", 
        "ingresses": null, 
        "instance_uuid": null, 
        "request_type": "CREATE_SERVICE", 
        "sla_uuid": null, 
        "status": "INSTANTIATING", 
        "updated_at": "2018-06-19T12:29:15.252Z", 
        "uuid": "d795b494-d1b7-402d-b92f-c6f56614b290"
    }```
```
{
        "began_at": "2018-06-19T12:29:14.820Z", 
        "blacklist": null, 
        "callback": null, 
        "created_at": "2018-06-19T12:29:14.866Z", 
        "customer_uuid": null, 
        "egresses": null, 
        "id": "b235b429-052d-483d-9da6-d01f6bf0d09e", 
        "ingresses": null, 
        "instance_uuid": "3767f191-6c77-482b-8688-67d3fdcf80d0", 
        "request_type": "CREATE_SERVICE", 
        "sla_uuid": null, 
        "status": "READY", 
        "updated_at": "2018-06-19T12:30:04.054Z", 
        "uuid": "d795b494-d1b7-402d-b92f-c6f56614b290"
    }