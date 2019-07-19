# Context
This wiki page describes the relationship between the GTK and the [Network Slice Manager](https://github.com/sonata-nfv/tng-slice-mngr).

# Slice management

# Slice instance management

# Slice Composition (Internal Connections among Network Services)
This sectiond escribes how the GTK helps by forwarding the right information to the IA or the MANO components in order to allow the slice-mngr to create the internal slice vlds to connect the network services composing a slice among them. The GTK will provide 5 enpoints which are related to the [IA RabbitMQ topics](https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference).

## VIM Networks
### (GET) VIMs Resources Information
The GTK receives the GET request from the slice-mngr and forwards it to the IA in order to get the latest infromation of all the registered VIMs in the Service Platform. With this information, slice-mngr cand ecide where to instantiate the different services composing the slice.

 - IA reference: https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#list-compute-vim
 - IA-MQRabbit Topic to subscribe: **infrastructure.management.compute.list**
 - internal request for the slice-mngr &rarr; action: **GET**, url:  **tng-gtk-sp:5000/slice/vims**
 - payload to forward from slice-mngr to the IA &rarr; null
 - response to forward from IA to slice-mngr &darr; 
 ```json
  {
  "vim_list": [
    {
      "vim_uuid": "String",
      "type": "String",
      "vim_city": "String",
      "vim_domain": "String",
      "vim_name": "String",
      "vim_endpoint": "String",
      "memory_total": "int",
      "memory_used": "int",
      "core_total": "int",
      "core_used": "int"
    }
  ],
  "ep_list": [
    {
      "nep_uuid": "String",
      "type": "String",
      "nep_name": "String"
    }
  ]
}
```

### (POST) Create Slice VLDs (slice internal networks)
The GTK receives the POSTrequest from the slice-mngr and forwards it to the IA in order to create the networks in each specified VIM in order to pass later on the IDs of the created networks to the MANO so it can stitch the new services instances to the right network.

 - IA reference: https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#create-networks-for-service-deployment
 - IA-MQRabbit Topic to subscribe: **infrastructure.service.network.create**
 - internal request for the slice-mngr &rarr; action: **POST**, url:  **tng-gtk-sp:5000/slice/networks**
 - payload to forward from slice-mngr to the IA &darr; 
 ```json
{
  "instance_id": "String",
  "vim_list": [
    {
      "uuid": "String",
      "virtual_links": [
        {
          "id": "String",
          "access": "String",
          "dhcp": "String",
          "cidr": "String",
          "qos": "String",
          "qos_requirements": {
            "bandwidth_limit": {
              "bandwidth": "int",
              "bandwidth_unit": "String"
            },
            "minimum_bandwidth": {
              "bandwidth": "int",
              "bandwidth_unit": "String"
            }
          }
        }
      ]
    }
  ]
}
```
   - response:
1.       from IA to GTK &rarr; {"request_status": "COMPLETED"|"ERROR", "message": ""|"error message"}
1.       from GTK to Gslice-mngr &rarr; ("", 201) | ({"error_msg":"string"}, 400)


### (DELETE) Remove Slice VLDs (slice internal networks)
The GTK receives the DELETE request from the slice-mngr and forwards it to the IA in order to remove the networks in each specified VIM.

 - IA reference: https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#delete-networks-for-service-deployment
 - IA-MQRabbit Topic to subscribe: **infrastructure.service.network.delete**
 - internal request for the slice-mngr &rarr; action: **DELETE**, url:  **tng-gtk-sp:5000/slice/networks**
 - payload to forward from slice-mngr to the IA &darr; null
 ```json
{
  "instance_id": "String",
  "vim_list": [
    {
      "uuid": "String",
      "virtual_links": [
        {
          "id": "String"
        }
      ]
    }
  ]
}
```
   - response:
1.       from IA to GTK &rarr; {"request_status": "COMPLETED"|"ERROR", "message": ""|"error message"}
1.       from GTK to slice-mngr; ("", 201) | ({"error_msg":"string"}, 400)

## WIMs Enforcement
### (GET) WIMs Information
The GTK receives the GET request from the slice-mngr and forwards it to the IA in order to get the latest infromation of all the registered WIMs in the Service Platform. With this information, slice-mngr can check if the VIMs where the NSs are placed can be interconnected through using the WIM-IA plugin.

 - IA reference: https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#list-wims
 - IA-MQRabbit Topic to subscribe: **infrastructure.management.wan.list**
 - internal request for the slice-mngr &rarr; action: **GET**, url:  **tng-gtk-sp:5000/slice/wims**
 - payload to forward from slice-mngr to the IA &rarr; null
 - response to forward from IA to slice-mngr &darr; 
 ```json
[
  {
    "uuid": "String",
    "name": "String",
    "attached_vims": [
      "Strings"
    ],
    "attached_endpoints": [
      "Strings"
    ],
    "qos": [
      {
        "node_1": "String",
        "node_2": "String",
        "latency": "int",
        "latency_unit": "String",
        "bandwidth": "int",
        "bandwidth_unit": "String"
      }
    ]
  }
]
 ```


### (POST) Configure WAN Connections
The GTK receives the POST request from the slice-mngr and forwards it to the IA, so this last compoennt will create the WAN connections between VIMs to interconnect NS palced in different VIMs.

 - IA reference: https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#configure-wan-for-service-instance
 - IA-MQRabbit Topic to subscribe: **infrastructure.service.wan.configure**
 - internal request for the slice-mngr &rarr; action: **POST**, url:  **tng-gtk-sp:5000/slice/wan-networks**
 - payload to forward from slice-mngr to the IA &darr;
 ```json
{
  "service_instance_id": "String",
  "wim_uuid": "String",
  "vl_id": "String",
  "ingress": {
    "location": "String",
    "nap": "String"
  },
  "egress": {
    "location": "String",
    "nap": "String"
  },
  "qos": {
    "latency": "int",
    "latency_unit": "String",
    "bandwidth": "int",
    "bandwidth_unit": "String"
  },
  "bidirectional": "bool"
}
```
   - response:
1.       from IA to GTK &rarr; {"request_status": "COMPLETED"|"ERROR", "message": ""|"error message"}
1.       from GTK to slice-mngr; ("", 201) | ({"error_msg":"string"}, 400)

### (DELETE) Deconfigure WAN Connections
The GTK receives the DELETE request from the slice-mngr and forwards it to the IA in order to remove the WIM connections between VIMs.

 - IA reference: https://github.com/sonata-nfv/tng-sp-ia/wiki/RabbitMQ-API-Reference#deconfigure-wan-for-service-instance
 - IA-MQRabbit Topic to subscribe: **infrastructure.service.wan.deconfigure**
 - internal request for the slice-mngr &rarr; action: **DELETE**, url:  **tng-gtk-sp:5000/slice/wan-networks**
 - payload to forward from slice-mngr to the IA &darr; null
 ```json
{
  "service_instance_id": "String",
  "wim_uuid": "String",
  "vl_id": "String"
}
```
   - response:
1.       from IA to GTK &rarr; {"request_status": "COMPLETED"|"ERROR", "message": ""|"error message"}
1.       from GTK to slice-mngr; ("", 201) | ({"error_msg":"string"}, 400)
