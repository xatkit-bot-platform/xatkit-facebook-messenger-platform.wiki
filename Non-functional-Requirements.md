* Code quality follows checkstyle's guidelines - is checked using Codacy in continuous integration. Using Codacy it should be an A.
* Code coverage is 100% - is checked using Codecov.
* The code should be maintainable to acceptable extent by Xatkit developers after Team Tutkit is done writing it. This is checked by Xatkit developers.
* Network Resilience - upon a connection issue, the last message should be resent at least 3 times with increasing delays. This is tested by breaking the connector and sending messages (which are logged).

**Used architecture in docs wiki**