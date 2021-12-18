The CLI has two modes:

Operational mode — mode to display the current status of the device. In operational mode, you enter commands to monitor and troubleshoot the network operating system, devices, and network connectivity.

Configuration mode—Use this mode to configure the device. In this mode, you enter statements to configure all properties of the device, including interfaces, general routing information, routing protocols, user access, and several system and hardware properties. Junos OS stores a configuration as a hierarchy of configuration statements.

When you enter configuration mode, you are viewing and changing a file called the candidate configuration. You use the candidate configuration file, you make configuration changes without causing operational changes to the current operating configuration, called the active configuration. The device does not implement the changes you added to the candidate configuration file until you commit the changes. Committing the configuration changes activates the revised configuration on the device. Candidate configurations enable you to alter your configuration without damaging your current network operations.
