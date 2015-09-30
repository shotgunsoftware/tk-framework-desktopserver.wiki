Welcome to the release notes for this Framework. Below you will find an overview of all the
changes we did for each release. We try to be as detailed as possible and include all
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v0.0.9
Better error handling.

* Details: 

- Introduced a new exception type that can be thrown when the server is started, PortBusyError.
- All exceptions now derive from BrowserIntegrationError, which derives from Exception.
- Redirecting stderr's from certificate registration commands to stdout so everything is captured.

# v0.0.8
Fixed a bug where launching DCCs in Windows kept port 9000 alive even tough the Desktop had been closed.

* Details: 

This issue was caused before file descriptors were inherited by child processes. Setting close_fds when launching an external processes prevents child processes to inherit the file descriptor for the port and to keep the port in use.

# v0.0.7
Fixed a bug where we weren't waiting for the reactor to completely stop when stopping the server.

# v0.0.6
Renamed folders to avoid reaching MAX_PATH characters in file paths on Windows.

# v0.0.5
Original release.
