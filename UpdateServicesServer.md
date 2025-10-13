## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Ensure** | Key | String | An enumerated value that describes if WSUS is configured. Default value is 'Present'. | `Present`, `Absent` |
| **Classifications** | Write | StringArray[] | Update classifications, * for all. | |
| **ClientTargetingMode** | Write | String | An enumerated value that describes if how the Target Groups are populated. Default value is 'Client'. | `Client`, `Server` |
| **ContentDir** | Write | String | Folder for WSUS update files. | |
| **Languages** | Write | StringArray[] | Update languages, * for all. | |
| **Products** | Write | StringArray[] | Update products, * for all. | |
| **ProxyServerBasicAuthentication** | Write | Boolean | Allow proxy server basic authentication. | |
| **ProxyServerCredential** | Write | PSCredential | Proxy server credential, omit for anonymous. | |
| **ProxyServerName** | Write | String | Proxy server to use when synchronizing, omit for no proxy. | |
| **ProxyServerPort** | Write | UInt16 | Proxy server port. | |
| **SetupCredential** | Write | PSCredential | Credential to be used to perform the initial configuration. | |
| **SQLServer** | Write | String | SQL Server for the WSUS database, omit for Windows Internal Database. | |
| **SynchronizationsPerDay** | Write | UInt16 | Synchronizations per day. | |
| **Synchronize** | Write | Boolean | Begin initial synchronization. | |
| **SynchronizeAutomatically** | Write | Boolean | Synchronize automatically. | |
| **SynchronizeAutomaticallyTimeOfDay** | Write | String | First synchronization. | |
| **UpdateImprovementProgram** | Write | Boolean | Join the Microsoft Update Improvement Program. | |
| **UpstreamServerName** | Write | String | Upstream WSUS server, omit for Microsoft Update. | |
| **UpstreamServerPort** | Write | UInt16 | Port of upstream WSUS server. | |
| **UpstreamServerReplica** | Write | Boolean | Replica of upstream WSUS server. | |
| **UpstreamServerSSL** | Write | Boolean | Use SSL with upstream WSUS server. | |
| **ProxyServerCredentialUsername** | Read | String | Proxy server credential username. | |

## Description

This resource is used to configure the Update Services Server.




