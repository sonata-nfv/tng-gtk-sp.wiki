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
  -d '{ "request_type":"CREATE_SLICE", "nstId":"3a2535d6-8852-480b-a4b5-e216ad7ba55f", "name":"Testing", "description":"Test desc", "slice_instance_ready_callback":"http://..."}' 
```

Where `nstId`, `name` and `description` have the same meaning as above, and:
* `request_type` must be `CREATE_SLICE` in this case
* `slice_instance_ready_callback` is the URL of a callback the Slice Manager will call when the slice instance is ready.

This new API would work as follows:

<p align="center"><img src="https://github.com/sonata-nfv/tng-gtk-sp/wiki/images/asynch_slice_request_v3.png" /></p>

(Edit [here](https://www.planttext.com/?text=ZPFHRi8m34NVynL-10du03HD85fDI8DD54tQKnKITqIKf4iTqFv-fYs3jGFjAMfh-zvxd4vAafx2FXSoaBDXlq4lf2BduTLvahce3nW-mfCat24MwCTWyGXbRXI2iJp2AkpnEOy6zTlKezHVgP9vlf5grnUNtlQasIgUhkCqUPxFOcZL9TMinSTTGUMynroISNOUzKNkN04P-qUfjh1C8WZ1QEu2sY8_hmLSwSF3iAE2_j3IqLKmqqdrQzADNF7gZPDrIgz4FNu6B0caKbWGQkWKBwRBbt5ZY0n_EfkilPsCZ4OZWLQBcz4yKl2sORYHfL4yC7ESMUwHAGQcQ2aXIQ4SLEEQpVEOwrpr0CKeJiJFvb7Nu8zRj7XWSNcscAwQUAO4xInsyDVXsjI1yKNlzx2Trj1ToeN8JschJpiM8VIswgUGPV_1LwlzSRTxhVjt-qQ4GbUhgm0stEv2heJ4X7tn3_eD))

These steps mean the following:

1. The **Portal** requests the **Gatekeeper** for a new **network slice instance**, giving it the Network Slice Template of the slice (`slice_ready_callback` is given by the **Gatekeeper**);
1. CREATE_SLICE 
1. new slice instance(nstID, correlationID)
1. new service instance(nsdID, si_ready_callback)
1. CREATE_SERVICE
1. request accepted 
1. instantiate service(nsdID)
1. return slice basic info: name, currentStatus, ...
1. slice creation requested
1. service instance READY
1. call si_ready_callback(nsdID)
1. do internall stuff
1. call slice_ready_callback(correlationID)
1. update slice request
1. slice ready

## Impact on using the Slice Manager with other SPs

We haven't dealt with this issue, we need to better understand how the alternative SPs work.