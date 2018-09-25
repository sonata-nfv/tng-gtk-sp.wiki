In v4.0, requesting a **network slice instance** is a **synchronous** process, even though the **network service** instantiation process that is below it is **asynchronous**. We want to fix that.

# External API

The currently used API is the following (synchronous):

```shell
$ curl -X POST <base_url>/api/v3/slice-instances \
  -d '{"nstId":"3a2535d6-8852-480b-a4b5-e216ad7ba55f", "name":"Testing", "description":"Test desc"}' 
```

where:
* `nstId` is the `UUID` of the slice template defining the slice to instantiate;
* `name` is the name given to this slice instance (and to their services instances);
* `description` is a description of the slice instance;

Being synchronous, this request often times out, since the creation of each service from the slice may take 2 to 4 minutes in total.

We would like to use the following (asynchronous):

```shell
$ curl -X POST <base_url>/api/v3/requests \
  -d '{ "request_type":"CREATE_SLICE", "nstId":"3a2535d6-8852-480b-a4b5-e216ad7ba55f", "name":"Testing", "description":"Test desc"}' 
```

Where `nstId`, `name` and `description` have the same meaning as above, and:
* `request_type` must be `CREATE_SLICE` in this case

![Asynchronous Slice instantiation request](https://www.plantuml.com/plantuml/img/VPFHQi8m58RlynJdKc7w03A6OiieJ3Ui37PLikHq5hEcIvEDlVrEqperjRqAJSz__k_yd2nhourrduenBgmsyAADvOgr1ymUu95RF29MQ1PGuW_KgX08HKd2Kk24pYIwQsypWrp-Pe8hzSx5SShEsh3JUXUlzd6MFYNh68AwrFVQV8mQ2cqCAcuBNIRHzCHxFxjoQQM2i9ewCFZbiBOecTAwWfp6HIuEi4qZSAwGP0BsWFIzPt3Hg6aRGg7v3h2apw7eXN3LQI26UFTAGVHABqmxTk12O4KZGAzuize-BpeWMz2l4sJBre3Cv_FUOAqid0S8B7eR0se6x8zxzlel3NHIaub5KtgzTNdEi9IiGHjClFMwiMAJO0s6atQLz97uZUZ27DqQRyIMn4Qlumy0)

Edit [here](https://www.planttext.com/?text=VPFHQi8m58RlynJdKc7w03A6OiieJ3Ui37PLikHq5hEcIvEDlVrEqperjRqAJSz__k_yd2nhourrduenBgmsyAADvOgr1ymUu95RF29MQ1PGuW_KgX08HKd2Kk24pYIwQsypWrp-Pe8hzSx5SShEsh3JUXUlzd6MFYNh68AwrFVQV8mQ2cqCAcuBNIRHzCHxFxjoQQM2i9ewCFZbiBOecTAwWfp6HIuEi4qZSAwGP0BsWFIzPt3Hg6aRGg7v3h2apw7eXN3LQI26UFTAGVHABqmxTk12O4KZGAzuize-BpeWMz2l4sJBre3Cv_FUOAqid0S8B7eR0se6x8zxzlel3NHIaub5KtgzTNdEi9IiGHjClFMwiMAJO0s6atQLz97uZUZ27DqQRyIMn4Qlumy0)
