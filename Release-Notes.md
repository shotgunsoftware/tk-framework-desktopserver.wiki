Welcome to the release notes for this Framework. Below you will find an overview of all the
changes we did for each release. We try to be as detailed as possible and include all
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v1.0.6
**2017-May-15**

Fix for v2 websockets protocol in regards to local file opening from the web app.

# v1.0.5
**2017-May-12**

[minor] Adds a missing constant.

# v1.0.4
**2017-May-12**

Continuation of the fix provided in v1.0.3 of the framework.

*Details:*

When an entity page is loaded and no entities of that type exist, we alert the action menu that pre-caching isn't possible. If the user then creates an entity, actions will be re-queried when the action menu is shown.

# v1.0.3
**2017-May-12**

Fixes a browser-integration bug where entity types with no existing entities were handled ungracefully.

# v1.0.2
**2017-May-11**

Fixes a bug when spawning an execute_command RPC method on Windows.

*Details:*

The issue revolved around spawning a blocking subprocess on Windows. The process would seemingly be killed prematurely, not allowing the process to finish its work.

# v1.0.1
**2017-May-10**

Adds entity type whitelisting to the v2 websocket server protocol.

*Details:*

When action menu items are requested by the Shotgun web app, the type of entity that the menu is attached to is passed down as part of the payload by the client. Given that many different entity types exist in Shotgun, a method of filtering out those entity types that do not receive Toolkit actions is required. That whitelist of entity types is built from a constant set of entity types that are always supported, but those entity types that the PublishedFile entity is allowed to link to in the current Project.

# v1.0.0
Adds support for descriptor-based pipeline configurations.

*Details:*

> Note: This release breaks API compatibility with the previous versions of the framework.

This update brings a couple of new features to the browser integration. It also has been refactored so it can be used as an actual framework in a pipeline configuration and to launch the browser integration.

### Speed enhancements to the browser integration

The browser integration is now much more efficient at generating and invalidating caches of actions that are accessible from the web-browser

### Adds support for descriptor-based pipeline configurations
Pipeline configurations using the new `descriptor` and `plugin_ids` fields are now supported by the browser integration.

# v0.0.20
This release fixes a certificate issue with Chrome 58+ on all platforms.

Please visit our [support page](https://support.shotgunsoftware.com/hc/en-us/articles/114094536273) to learn more about this issue and how to update your Shotgun Desktop installation.

# v0.0.19
Creates the certificate registry for a Linux user account that doesn't have one.

# v0.0.16
OSX 10.7 is now supported.

# v0.0.15
Better support for network paths in the file dialog.

*Details:*

For MacOS, we've added a link to the `/Volumes` folder in the dialog's sidebar so mounted shares can be accessed.
For all platforms, you can now edit the box at the top of the dialog to specify any path, including UNC paths on Windows.

# v0.0.14
Logger does not log the command line anymore on error and various usability fixes.

# v0.0.12
Fixed the DUPLICATE_SAME_ACCESS error when generating certificates on Windows.

# v0.0.11
Command-line based certificate generation and configuration file.

*Details*: 

- Added a new python script under app/certificates.py that allows to generate the certificate on the command line.
- Added a configuration sample file at app/config.ini.example
- Both app.py and certificates.py can be run with --configuration that will point to a configuration file.
NOTE: Certificate generation on Linux only works for Chrome. Firefox still needs the certificate to be imported manually.

# v0.0.10
Better error handling.

*Details*: 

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
