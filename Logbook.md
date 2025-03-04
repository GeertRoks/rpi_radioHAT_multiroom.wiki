This page documents how some things work of 3rd party components

## Snapcast API
Send commands to the server at port `1780` and api path `/jsonrpc`. A command consists of a json object that is send as an http POST request. The json object is structured like this: `{'id':<id>,'jsonrpc':'2.0','method':'<snapcast_method>'}. The response of a request has the same id as the request and serves only for indicating what the request is responed to.

The method is the main part of the command. It can be set to any of the supported methods. There are four groups of snapcast methods. Documentation of these methods can be found at https://github.com/badaix/snapcast/blob/develop/doc/json_rpc_api/control.md

| Client            | Group            | Server               | Stream              |
|-------------------|------------------|----------------------|---------------------|
| Client.GetStatus  | Group.GetStatus  | Server.GetRPCVersion | Stream.Control      |
| Client.SetVolume  | Group.SetMute    | Server.GetStatus     | Stream.SetProperty  |
| Client.SetLatency | Group.SetStream  | Server.DeleteClient  | Stream.AddStream    |
| Client.SetName    | Group.SetClients |                      | Stream.RemoveStream |
|                   | Group.SetName    |                      |                     |

The server also broadcasts notifications for some events (Find out: only on websockets? or broadcast over UDP?)

| Client                  | Group                 | Server          | Stream              |
|-------------------------|-----------------------|-----------------|---------------------|
| Client.OnConnect        | Group.OnMute          | Server.OnUpdate | Stream.OnProperties |
| Client.OnDisconnect     | Group.OnStreamChanged |                 | Stream.OnUpdate     |
| Client.OnVolumeChanged  | Group.OnNameChanged   |                 |                     |
| Client.OnLatencyChanged |                       |                 |                     |
| Client.OnNameChanged    |                       |                 |                     |

Python code for sending requests to API
```[lang=python]
import requests

url = 'http://<ip_address_of_snapcast_server>:1780/jsonrpc'
req = {'id':2,'jsonrpc':'2.0','method':'Server.GetStatus'}
headers = {'Accept': 'application/json', 'Content-Type': 'application/json'}

res = requests.post(url, json=req, headers=headers)

print(res.status_code)
print(res.headers)

try:
    print(res.json())
except Exception as e:
    print("Error with json")
```