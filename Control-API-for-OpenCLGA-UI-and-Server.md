We introduced server and client to support GA computation across different devices/computers. But we don't have an UI to control it. Before implementing the UI, we need to define the protocol for them, that is Control API. Control API is comprised of three parts: controls, states, and events.

## Base
Control API is based on the Web Socket API of browsers. All messages are exchanging through the data field of MessageEvent. The basic data payload example can be found as:

```json
    {
      "data": {
        "control": "run",
        "payload": {
          "mutation_ratio": 0.15,
          "crossover_ratio": 0.8
        }
      }
    }
```

This JSON object the received MessageEvent object. In the data field, we put a control message which is from UI to request the execution of OpenCLGA. In this message, it has an optional payload which is the crossover and mutation ratio.

Besides control message, we have status message and event message. These two messages are from server to UI.

## Control Message

## Status Message

## Event Message