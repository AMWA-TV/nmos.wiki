The following test suites are recommended for confirming implementations' adherence to the NMOS specifications. At present there are no test suites which guarantee that a Node or registry is fully compliant with the IS-04/05 specifications, however work is ongoing in this area.

| Test Suite | Specifications |
| ---------- | -------------- |
| [AMWA-TV/nmos-testing](https://github.com/AMWA-TV/nmos-testing) | IS-04, IS-05, IS-06, IS-07, IS-08, IS-09,  IS-10, BCP-002, BCP-003 |

In addition, the following tools may be useful for testing related standards and specifications:

| Test Suite | Description |
| ---------- | ----------- |
| [Streampunk/sdpoker](https://github.com/Streampunk/sdpoker) | Test tool for SDP files conforming to the ST.2110 standards |

## Joint Reference Implementation
A [joint reference implementation VM](https://github.com/bbc/nmos-joint-ri) has been developed that demonstrates the operation of IS-04/05 together along with a registry, to serve both as example behaviour and a mock device for API clients.