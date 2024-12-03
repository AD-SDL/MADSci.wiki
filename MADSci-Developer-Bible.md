# MADSci Developer Bible

Rules to live by when developing for MADSci.

## Managers and Clients

- Functionality of the system should be broken up into `Managers` and `Clients`.
- Managers should be central arbiters of their respective functionality, with Clients used by other parts of the system to interact with the Managers.
  - For example, the `ResourceManager` is the central authority for the resources it manages, while other parts of the system use the `ResourceClient` to interact with the resources via the manager.
- Managers should play nice with distributed systems: they should use a language- and system-agnostic communications interface that can be used over the network, such as REST HTTP APIs.
- Managers should be solely in charge of interfacing with things like databases.
- Clients should _not_ be directly interacting with databases
- Clients should be dependency light and standardized.
- Managers should be modular: a user should be able to write and use their own manager implementation in place of a default implementation, so long as it implements a compliant version of the existing manager's API.
