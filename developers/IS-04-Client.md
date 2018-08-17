Please refer to the [Generic API Client](Generic-API-Client) page as a starting point before considering the specifics below.

Further documentation for WebSocket communication is available [here](https://github.com/AMWA-TV/nmos-discovery-registration/blob/v1.2.x/docs/4.2.%20Behaviour%20-%20Querying.md#creating-a-websocket-subscription).

## Basic Guide
1. Discover an appropriate Query API using DNS Service Discovery.
2. Select the maximum API version from those supported by the Query API which your client also supports.
3. Issue a POST request to the /subscriptions resource of the Query API, including any basic or advanced query parameters to restrict the returned resources using the 'params' object.
4. Connect to the WebSocket returned by the API, and populate your interface using the [initial sync](https://github.com/AMWA-TV/nmos-discovery-registration/blob/v1.2.x/docs/4.2.%20Behaviour%20-%20Querying.md#resources-unchanged-sync-event) message.
5. Update your interface's contents as changes arrive via the WebSocket channel.

## Best Practice
* Make use of the [Query API downgrade](https://github.com/AMWA-TV/nmos-discovery-registration/blob/v1.2.x/docs/2.5.%20APIs%20-%20Query%20Parameters.md#downgrade-queries) function wherever possible. This ensures that you can display Nodes and their resources via your interface, even if they only support a lower version of the API specifications.
* Use [basic queries](https://github.com/AMWA-TV/nmos-discovery-registration/blob/v1.2.x/docs/2.5.%20APIs%20-%20Query%20Parameters.md#basic-queries) (and [advanced query language](https://github.com/AMWA-TV/nmos-discovery-registration/blob/v1.2.x/docs/2.5.%20APIs%20-%20Query%20Parameters.md#advanced-rql-queries-optional) where available) to cut down on the volume of resources returned to your client.
* Observe and interpret all of the TXT records returned with the DNS Service Discovery responses. These indicate the preferred API instance to use (via 'pri'), the API versions supported (via 'api_ver') and the protocol supported (via 'api_proto').
* If a WebSocket connection fails, do not attempt to reconnect to it as messages may have been missed. Create a new subscription with this API or a different one if required. If all available APIs return errors, use an exponential backoff algorithm when retrying until a success code is returned.
