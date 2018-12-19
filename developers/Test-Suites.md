The following test suites are known to exist for confirming implementations' adherence to the NMOS specifications. At present there are no test suites which test that a Node or registry is fully compliant with the IS-04/05 specifications, however work is ongoing in this area.

| Test Suite | Specifications |
| ---------- | -------------- |
| [AMWA-TV/nmos-testing](https://github.com/AMWA-TV/nmos-testing) | IS-04 v1.x, IS-05 v1.x, IS-06 v1.x, IS-07 v1.x, IS-08 v1.x |
| [RiedelCommunications/test-nmos-is0405](https://github.com/RiedelCommunications/test-nmos-is0405) | IS-04 v1.x,  IS-05 v1.x |
| [Streampunk/zenmos](https://github.com/Streampunk/zenmos) | IS-04 v1.x |

In addition, the following tools may be useful for testing related standards and specifications:

| Test Suite | Description |
| ---------- | ----------- |
| [Streampunk/sdpoker](https://github.com/Streampunk/sdpoker) | Test tool for SDP files conforming to the ST.2110 standards |

## Joint Reference Implementation
A [joint reference implementation VM](https://github.com/bbc/nmos-joint-ri) has been developed that demonstrates the operation of IS-04/05 together along with a registry, to serve both as example behaviour and a mock device for API clients.