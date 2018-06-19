This wiki page documents the `tng-gtk-sp` usage.

```shell
$ http pre-int-sp-ath.5gtango.eu:32002/api/v3/services
```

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