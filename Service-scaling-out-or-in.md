Impact on Policies? No impact at first. Later we can validate if the VNF to be scaled has an active Policy running, and prevent the extra request.

# Scaling out

```shell
$ http pre-int-sp-ath.5gtango.eu:32002/api/v3/requests request_type=SCALE_SERVICE scaling_type=ADD_VNF instance_uuid=b38a0407-d3d4-4473-92cf-990ef4b008f1 vnfd_uuid=22fd9b5f-6e5e-48fa-9906-9f83e74f3b77
HTTP/1.1 201 Created
Content-Length: 558
X-Timing: 0.232925536
connection: close
content-type: application/json
x-content-type-options: nosniff

{
    "blacklist": "[]",
    "callback": "",
    "created_at": "2019-04-05T10:41:59.197Z",
    "customer_email": null,
    "customer_name": null,
    "description": "",
    "duration": 0.0,
    "egresses": "[]",
    "error": "",
    "function_uuids": null,
    "id": "0963e5d6-1d36-414f-a927-f997bfc3a4e0",
    "ingresses": "[]",
    "instance_uuid": "b38a0407-d3d4-4473-92cf-990ef4b008f1",
    "name": "",
    "number_of_instances": "1",
    "request_type": "SCALE_SERVICE",
    "scaling_type": "ADD_VNF",
    "service_uuid": null,
    "sla_id": null,
    "status": "NEW",
    "updated_at": "2019-04-05T10:41:59.197Z",
    "vim_uuid": "",
    "vnfd_uuid": "22fd9b5f-6e5e-48fa-9906-9f83e74f3b77"
}
```

# Scaling in

scaling_type: 'addvnf'
service_instance_id: 33b4d018-d19c-46b0-9aad-c1e0cb54c4d5
vnfd_id: 9c4d18c2-a31c-43b6-bda5-f9976a88ab2d
constraints:
  vim_id: 1111-22222222-33333333-4444