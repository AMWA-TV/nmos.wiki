Please refer to the [Generic API Server](Generic-API-Server) page as a starting point before considering the specifics below.

## Basic Guide

1. Expose an IS-04 Node API and IS-05 Connection API from a suitable port on your host (preferably 80 for HTTP and 443 for HTTPS)
2. Discover an appropriate IS-04 Registration API using DNS Service Discovery.
2. Select the maximum API version from those supported by the Registration API which your Node also supports.
3. Issue a POST request to the /resource resource of the Registration API for each resource from your Node API. Simultaneously issue periodic heartbeats to the /health/nodes/id resource, where 'id' matches your Node ID.
4. Issue POST requests to the /resource resource of the Registration API each time one of your Node's resources is modified, ensuring that the 'version' attribute of the resource is updated when doing so.

## Best Practice
* Observe and interpret all of the TXT records returned with the DNS Service Discovery responses. These indicate the preferred API instance to use (via 'pri'), the API versions supported (via 'api_ver') and the protocol supported (via 'api_proto').
* If a Registration API request fails, follow the procedures described [here](https://github.com/AMWA-TV/nmos-discovery-registration/blob/v1.2.x/docs/4.1.%20Behaviour%20-%20Registration.md#error-conditions) and in the notes below, including use of exponential backoff when error responses are returned.
* Permit re-configuration of your Node's heartbeat interval, whilst observing the required defaults.

### Registration Procedure

The following flowchart shows the current best practice for a state machine which handles registrations with an IS-04 Registration API.

![Node Registration Flowchart](developers/images/Node-Registration-Flow.png)

### Identifier Persistence

Persistent identity helps to ensure that users' expectations meet with reality. For example, if a piece of equipment is switched off and back on, the user would expect it to return with the same signals routed to and from the same ports. A control system managing this can only do so if the identifiers used by the Node remain the same.

UUIDs are used throughout the NMOS data model, and can be generated in a number of ways (including from hardware addresses) in order to achieve consistent behaviour (see RFC 4122).

### Multiple Network Interfaces

Guidance coming shortly...

### Mixed Version Registries

Guidance coming shortly...

## Testing Unicast Discovery

See the [Configuration Guide](Configuration-Guide) for how to configure a DNS server to advertise a Registration or Query API.

## IS-04/05 Interoperability

The Connection Management API shares a data model with the NMOS IS-04 specification, and as a result it is designed to be used alongside it. The following implementation notes identify correct behaviour for doing this.

When this API is used alongside IS-04 in a deployment, the IS-04 APIs should be operating at version 1.2 or greater in order to ensure full interoperability.
Discovery

The Connection Management API should be advertised as a ‘control’ endpoint when publishing a compliant NMOS Device. By using the common type ‘urn:x-nmos:control:sr-ctrl/v1.0’, control interfaces can identify all Devices which implement the Connection Management API, and the URLs required to access them.

Example: The ‘controls’ attribute of a single NMOS Device

```json
"controls": [
  {
    "type": "urn:x-nmos:control:sr-ctrl/v1.0",
    "href": "http://192.168.10.3/x-nmos/connection/v1.0/"
  }
]
```

Note as above that the API version is included in the ‘type’, and in the ‘href’. As new versions of the Connection Management API are published, further control endpoints may be advertised for Devices which support multiple versions simultaneously.

More details about multi-version support can be found in 5.0. Upgrade Path.

A given instance of the Connection Management API may offer control of multiple Devices in a Node from a single URI. Alternatively there may be multiple instances of the API on one Node, each corresponding to one Device. A seperate ‘control’ endpoint for each Device’s Connection Management instance must be advertised, even if the URI is the same.

### Sender & Receiver IDs

The UUIDs used to advertise Senders and Receivers in the Connection Management API must match those used in a corresponding IS-04 implementation.

### Version Increments

In order to prevent unnecessary polling of the Connection Management API, changes to active connection parameters should be signalled via the IS-04 versioning mechanism. When the ‘active’ parameters of a Sender or Receiver are modified, or when a re-activation of the same parameters is performed, the ‘version’ attribute of the relevant IS-04 Sender or Receiver must be incremented.

### Identifying Active Connections

In order to populate the ‘subscription’ attribute of IS-04 Senders and Receivers, the Connection Management API includes keys for ‘sender_id’ and ‘receiver_id’ in its staged parameters. These should be used to signal that a Sender or Receiver is being connected to another NMOS compatible Sender or Receiver.
Support For Legacy IS-04 Connection Management

The Connection Management API supersedes the now deprecated method of updating the ‘target’ resource on Node API Receivers in order to establish connections. The two methods of operation are likely to co-exist until Version 2.0 of IS-04. As such the following best practice should be followed when both are in use:

* Where a client updates the Node API subscription, the result on the Connection Management API should be the same as if the client had first staged the parameters and then called an immediate activation. That is to say that the new parameters will be reflected both in the staged and active endpoints of the Receiver.
* Where a client updates a Connection Management API Receiver the active ‘sender_id’ parameter should be populated in the Node API subscription parameter with key ‘sender_id’.
* After a Connection Management API activation the corresponding Sender or Receiver’s ‘version’ property should be updated to the instant of the activation.

Should staged modifications be present when a legacy activation is performed, these parameters must be discarded in favour of those provided via the Node API interface.