We introduced server and client to support GA computation across different devices/computers. But we don't have an UI to control it. Before implementing the UI, we need to define the protocol for them, that is Control API. Control API is comprised of three parts: controls, states, and events.

## Base
Control API is based on the Web Socket API of browsers. All messages are exchanging through the data field of MessageEvent. The basic data payload example can be found as:

```json
    {
      "data": {
        "control": "run",
        "payload": {
          "prob_mutation": 0.15,
          "prob_crossover": 0.8
        }
      }
    }
```

This JSON object the received MessageEvent object. In the data field, we put a control message which is from UI to request the execution of OpenCLGA. In this message, it has an optional payload which is the crossover and mutation ratio.

A message without payload look like this one:

```json
{
  "data": {
    "control": "run"
  }
}
```

Besides control message, we have status message and event message. These two messages are from server to UI.

## Control Message

Control messages are sent from UI to server. The control message has 6 types: prepare, pause, restore, run, save, stop.

- prepare: this message creates an OpenCLGA instance and calls `prepare` API. The payload of this type contains generation count, population count, crossover ratio, mutation ratio, repopulating options, sharing options. An example can be found:

```json
{
  "data": {
    "control": "prepare",
    "payload": {
      "termination_type": {
        "count": 100000
      },
      "populations": 1000,
      "prob_mutation": 0.1,
      "prob_crossover": 0.8,
      "repopulating_type": {
        "min_avg": 1
      },
      "sharing_best_after": 10
    }
  }
}
```


- pause: this message calls `pause` API of OpenCLGA. There is no payload needed for this type.
- restore: this message calls `restore` API of OpenCLGA. The payload of this type is a saved token for restoring. The saved token can be obtained from save event, which is dispatched when OpenCLGA finishes a save operation. An example can be found:

```json
{
  "data": {
    "control": "prepare",
    "payload": {
      "token": ".........."
    }
  }
}
```

- run: this message calls `run` API of OpenCLGA. The payload of this type is optional. We can override mutation ratio or crossover ratio through this message.
- save: this message calls `save` API. After OpenCLGA saved, it sends an save event to notify user the saved token. There is no payload of this type.
- stop: this message calls `stop` API. There is no payload of this type.

## Status Message

## Event Message