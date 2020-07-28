# Settings for the Rediscovery Service

You can change this Settings in the `appsettings.json` file.

### IdentitySettings

| Key | Description |
| ----------- | ----------- |
| Secret | Additional salt for password hashing |
| PasswordKeyLength | Password length |
| AnonymousLogin | Allow anonymous device login |


### RemoteResourceSettings

| Key | Description |
| ----------- | ----------- |
| RediscoveryManagerDeviceIdentifier | Device identifier used by Manager & Manager GUI |
| RediscoveryManagerAutoConnect | Manager & Manager GUI auto connects to the Service on starting |
| RediscoveryManagerPath | Path to the Manager directory |
| RediscoveryManagerGUIPath | Path to the Manager GUI directory |
| RediscoveryDiscoveryServicePath | Path to the Discovery service directory |

### AppSettings

| Key | Description |
| ----------- | ----------- |
| DesktopName | Name used instead of the Machine name |
| ServiceVersion | - |
| AppMinimumVersion | - |
| HostIpAddress | IP address to use |
| HostPort | Port to use |
| HostPortHttps | Port for HTTPS to use |
| ServerCertificatePassword | - |
| ServerCertificateFriendlyName | - |
| DatabasePath | Save path for the Service SQLite Database |
| RemoteLogger | Log Level for the remote logger |
| RemoteLoggerModuleName | Remote logger module name |
| AppDataFolder | Folder name in AppData |
| ServiceDisplayName | Name used instead of the Machine name |
| FirewallRuleName | Name used for the Firewall rule |
| Plugins | Array to plugin directories |

### Roles

| Key | Description |
| ----------- | ----------- |
| DeviceRoleName | Role name for Devices (Android client) |
| ResourceConsumerRoleName | Role name for resource consumer (Manager & Manager GUI) |
| ResourceConsumers | Identifier for allowed Resource consumer |


