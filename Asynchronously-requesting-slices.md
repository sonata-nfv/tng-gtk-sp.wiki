In v4.0, requesting a **network slice instance** is a **synchronous** process, even though the **network service** instantiation process that is below it is **asynchronous**. We want to fix that.

For further information check [this Slice Manager page](https://github.com/sonata-nfv/tng-slice-mngr/wiki/Asynchronization-with-MANO-GK-Portal).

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

<p align="center"><img src="https://github.com/sonata-nfv/tng-gtk-sp/wiki/images/asynch_slice_request_v4.png" /></p>

(Edit [here](https://www.planttext.com/?text=ZPFTRi8m38NlynI-10bu03HD8AWcfC4cYYRjgWg9Eo9AqgKEQ6y_zuV1se5s5RLrpZd-x4uAafx28HCoaBFXi4Klf2BduTLvafce3nW-mfCat2FcwCTWyGH5PXI2iInX5VRuNCpxubBLlZDRHzDDbCJFYra4hRgur4gM7tUa1_NRnAFKNucIMRQLQZy0vRp7J99njlJFdCiXvVmerGvMyHn2C9grW7R8pni1LwdWOTZnHdzikUlAtRIi-x-LRdGRhT-utqxfbQd7pu05WLGASq8DdUBbTFKoRWAHuK_da7MsCiXeD19ejRZPcaSAtZPajx8mYWLJnptB0pB5m1GjnIGf58DAhfayorptLGieHb4IFuT7NOC_xT3YaStbEMAoRjep1MXdiOE_RgvD7HZV_FqUjd8CtQ5SYFoKjkvfnoQ4tbRtAQJfV_3LRdyiOA-rVxSt8kIw6bq5iE5s5t9b92QSYt_GRm00))

These steps mean the following:

1. The **Portal** requests the **Gatekeeper** for a new **network slice instance**, giving it the Network Slice Template UUID of the slice;
1. The **Gatekeeper** registers the `CREATE_SLICE` request, giving it a `correlation ID` to be passed to the **Slice Manager**...
1. ...and requests the new slice instance to the **Slice Manager**;
1. For every NS in the Slice Template, the **Slice Manager** asks the **Gatekeeper** for a new **service instance**, passing the `NSD UUID` and a `si_ready_callback` URL (this is the usual flow for instantiating a service);
1. The **Gatekeeper** registers the `CREATE_SERVICE` request, giving it a `service instantiation correlation ID` to be passed to the **MANO**;
1. The **Gatekeeper** notifies the **Slice Manager** that the service instantiation request was accepted...
1. ...and passes it to the **MANO** (with the corresponding NSD, VNFDs and the `service instantiation correlation ID`);
1. When all service instantiations have been requested, the **Slice Manager** returns to the **Gatekeeper** the slice instance basic info (`name`, `currentStatus`, ...);
1. The **Gatekeeper** can then notify the **Portal** that the slice creation request was successfuly saved;
1. For every service instance requested, the **MANO** notifies the **Gatekeeper** in the usual way (by message)...
1. ...which then uses the `si_ready_callback` to notify the **Slice Manager** of the readiness (or error) of the service instance);
1. The **Slice Manager** does some internall work;
1. When all service instances have been created (or any in error), the **Slice Manager** calls the **Gatekeeper**´s `slice_ready_callback` to notify it of the slice instantiation result;
1. The **Gatekeeper** updates the slice instantiation request data...
1. ...and notifies the **Portal** about the fact.

# Foreseen changes
The following are the foressen changes, in order to implement this flow:

1. The **Slice Manager** will have to provide
## Impact on using the Slice Manager with other SPs

We haven't dealt with this issue, we need to better understand how the alternative SPs work.