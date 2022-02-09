# Replication Manager

### Overview

**NOTE**: Until Legacy Scene Replication is removed, all nodes and components **must** be created in `LOCAL` mode!

`ReplicationManager` is the core component that drives `Scene` replication over `Network`.

`ReplicationManager` has three modes of execution:

* **Standalone**. `Scene` is neither server nor client.

  If `ReplicationManager` is created manually, it stays in **Standalone** mode.

  If client got disconnected from the server, `ReplicationManager` transitions to **Standalone** mode automatically.

  **Standalone** mode enables reusing the logic in `NetworkObject`s for local game modes.

* **Server**. `Scene` is running on the server.

  When `Connection::SetScene` is called on server, `ReplicationManager` is automatically created for this scene if missing and transitions to **Server** mode.

  `ServerReplicator` utility class performs all server-side logic.

* **Client**. `Scene` is running on the client.

  When `Network::Connect` call with non-null `Scene` is successful, `ReplicationManager` is automatically created for this scene if missing and transitions to **Client** mode.

### Time Management
