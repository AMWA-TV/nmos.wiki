The NMOS specifications make extensive use of pre-existing technologies which are defined in other documents such as IETF RFCs. In most cases it should not be necessary to implement these technologies from the ground up. The following pointers are provided to some useful libraries which already implement commonly used technologies in a variety of programming languages.

## HTTP API Frameworks

| Library | Language |
| ------- | -------- |
| [Flask](http://flask.pocoo.org/) | Python |

## HTTP Clients

| Library | Language |
| ------- | -------- |
| [Requests](http://docs.python-requests.org/en/master/) | Python |

## DNS Service Discovery (DNS-SD)

| Library | Language | Multicast Support | Unicast Support | Caveats |
| ------- | -------- | ----------------- | --------------- | ------- |
| [pybonjour](https://code.google.com/archive/p/pybonjour/) | Python | Y | Y* | Supports Unicast queries on Windows and Mac but not Linux |
| [python-zeroconf](https://github.com/jstasiak/python-zeroconf) | Python | Y | N | Unicast support is only for TLDs other than '.local' via mDNS, which is inappropriate for our use. Appears to rely upon services such as Avahi to resolve A record queries. Newer versions cannot advertise the over-long _nmos-registration._tcp name without modification (see [#34](https://github.com/AMWA-TV/nmos-discovery-registration/issues/34) and [zeroconf-monkey](https://github.com/bbc/rd-ext-lib-zeroconf-monkey)). |
| [avahi-python](https://github.com/lathiat/avahi) | Python | Y | Y* | Unicast support requires re-querying of the Avahi daemon periodically. There can be issues closing sockets when doing this resulting in file descriptor leaks. |
| [dnspython](http://www.dnspython.org/) | Python | N | Y | |
| [avahi-...](https://github.com/lathiat/avahi) | C | Y | ? | |
| [mDNSResponder](https://opensource.apple.com/tarballs/mDNSResponder/) | C | Y | Y* | Cannot handle the _nmos-registration._tcp name when using unicast DNS (see [#34](https://github.com/AMWA-TV/nmos-discovery-registration/issues/34)) |
