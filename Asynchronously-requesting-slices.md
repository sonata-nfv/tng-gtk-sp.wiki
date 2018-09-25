In v4.0, requesting a **network slice instance** is a **synchronous** process, even though the **network service** instantiation process that is below it is **asynchronous**. We want to fix that.

# External API

The currently used API is the following (synchronous):

```shell
$ curl -X POST <base_url>/api/v3/slice-instances \
  -d '{"nstId":"3a2535d6-8852-480b-a4b5-e216ad7ba55f", "name":"Testing", "description":"Test desc"}' 
```

We would like to use the following (asynchronous):

```shell
$ curl -X POST <base_url>/api/v3/requests \
  -d '{ "request_type":"CREATE_SLICE", "nstId":"3a2535d6-8852-480b-a4b5-e216ad7ba55f", "name":"Testing", "description":"Test desc"}' 
```

Slice instantiation parameters:

```shell
{"name": "nsiName", "description": "nsiDescription", "nstId": "nstID"}
```
