This wiki page summarizes the usage of the 

```sh
$ http pre-int-sp-ath.5gtango.eu:32002/api/v3/slas/licenses
HTTP/1.1 200 OK
Content-Length: 915
X-Timing: 0.097438419
connection: close
content-type: application/json
date: Thu, 02 May 2019 14:57:03 GMT

[
    {
        "allowed_instances": "20",
        "current_instances": "1",
        "cust_email": "sonata@support.com",
        "cust_username": "tango",
        "license_exp_date": "2019-12-01T00:00:00Z",
        "license_status": "active",
        "license_type": "public",
        "ns_uuid": "c8516c2b-1f2e-4457-b1b1-3e8e7bc54032",
        "nsi_uuid": "h8516c2b-1f2e-4457-b1b1-3e8e7bc55725",
        "sla_uuid": "3936f30c-459b-49a6-a899-8ee07285879c"
    },
    {
        "allowed_instances": "10",
        "current_instances": "1",
        "cust_email": "",
        "cust_username": "",
        "license_exp_date": "30/5/2019",
        "license_status": "inactive",
        "license_type": "public",
        "ns_uuid": "b0f2f090-1104-4271-9612-8010b5696043",
        "nsi_uuid": "",
        "sla_uuid": "ca90502a-8461-4dc6-ae47-a987ccd604b7"
    },
    {
        "allowed_instances": "10",
        "current_instances": "1",
        "cust_email": "",
        "cust_username": "",
        "license_exp_date": "30/5/2019",
        "license_status": "inactive",
        "license_type": "public",
        "ns_uuid": "b0f2f090-1104-4271-9612-8010b5696043",
        "nsi_uuid": "",
        "sla_uuid": "ca90502a-8461-4dc6-ae47-a987ccd604b7"
    }
]
```