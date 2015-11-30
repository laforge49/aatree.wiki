[[API]]

Db agent is a component that provides access to a database via an agent. It supports the following API:

- (aatree.db-agent-trait this) Returns an updated options map (this), which supports the rest of the API.
- (aatree.core.db-get-state this) Returns the state of the database.
- (aatree.core.db-get-state this [keys]) Uses get-in to return some selected content of the database.
- (aatree.core.db-send-updater this f) Uses send to call (f this db-state) into the context of the database for processing The returned value of f must be the updated db-state. If an exception is thrown by f, the stack trace is printed and the exception is rethrown.
- (aatree.core.db-update this f) Sends the function using db-send-updater and then waits for completion. If :send-update-timeout is specified in opts, then a timeout will occur after the given number of milliseconds.

See also [Db-agent Options](Options#db-agent-options).
