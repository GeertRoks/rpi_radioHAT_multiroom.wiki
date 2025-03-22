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

## MPD API
The MPD API is not very clearly documented. [This page](https://mpd.readthedocs.io/en/latest/protocol.html) documents the available commands that the API supports, but does not show how to connect to the API. I suspect that MPD uses an TCP API and there is no REST API. There has been a lot of requests for Websocket and REST APIs, but [the maintainer does not seem interested in implementing such an API](https://github.com/MusicPlayerDaemon/MPD/issues/1808).

From [this issue on the MPD github](https://github.com/MusicPlayerDaemon/MPD/issues/1511), it seems that you can wrap MPD with a tool like [websockify](https://github.com/novnc/websockify) to open its API using a a websocket on ws://<ip-of-mpd-server>/ws for unencrypted and `wss://<ip-of-mpd-server>/ws` for encrypted connections.

There are also a lot of other other projects that create a bridge (which seem not the most actively maintained)
- python module: https://github.com/Mic92/python-mpd2
- JavaScript module: https://github.com/hbenl/mpc-js-core
- REST proxy: https://github.com/christianwicke/togglempc

It might be possible to easily send TCP commands from python (source: [Stackoverflow](https://stackoverflow.com/questions/7749341/basic-python-client-socket-example)):

```
import socket

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(('localhost', 6600))
s.send("status\n".encode())
data = s.recv(1024)
print(data.decode())
s.close()
```