This wiki page describes other endpoints provided by the component.

# Root
The root (`/`) endpoint of this component can be accessed to return the API it implements (still a WiP).

```shell
$ curl :api_root/
```

# Pings
In order for the component to communicate it is alive, the following command can be issued:

```shell
$ curl :api_root/pings
```

An `HTTP` return code of `200` will indicate that the component is alive. In the current implementation, the answer will be a `Content-Type` of `application/json`, like in:

```json
{ "alive_since": "2018-05-14 10:53:41 UTC"}
```