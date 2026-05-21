# Configuration

After the Docker container has been successfully started
the **SDEX Suite** module runtime can be configured via
the web interface. To connect to the web interface of the module
point a browser to the address of the system executing the Docker module.
For example:  

| With TLS | Without TLS |
| --- | --- |
| [https://localhost](https://localhost) | [http://localhost:8099](http://localhost:8099) |
| [https://localhost:1443](https://localhost:1443) | |

## Login

A login page is shown. If this is the first time running the
**SDEX Suite** module use the [default credentials](defaults.md)  
![login](../documentation_pics/login.png)

### Secure Admin Account

**Recommendation:**  
We strongly recommend to replace the default administrator password with an
individual, secure password.  
To change the administrator password navigate to
***General Settings -> Users & Identity Management -> Users & Identities***
and select the ***admin*** user as shown in the following screenshot:  
!["General Settings" -> "Users & Identies"](../documentation_pics/edit-admin1.png)

- Click the ***Edit user*** ![edit_user](../documentation_pics/edit_user.png) button
- On the following user settings page select ***Change Password***.
- In the change password input fields enter the new password in each of the two fields.
- Finally click the ***Save*** button.

## Status

On top of each page a module information summary is presented.  
![toprow_status](../documentation_pics/toprow_status.png)  
The status displays if the module is in running or in halted mode. It also
includes information about the current license status. If the module is
running in demo mode, the keyword *DEMO* is appended to the status.
The user that is currently logged in is presented in a separate information box.
Use the ***Logout*** button to logout the current user, close the session and
return to the [login page](#login)  

## Navigation

On the left hand side a navigation pane is provided to switch between the
different configuration sections.  

![navpane](../documentation_pics/navpane.png)

## Connectivity

The Connectivity section contains the configuration of the OPC UA Server modules
and the PLC Connectivity subsections.

The OPC UA Server functionality and configuration is described at the
[OPC UA Configuration page](../common/opcua.md).

The PLC connectivity is described in detail in the appropriate section of the
**SDEX Suite** documents:

- **Siemens Simatic S7-1200 and S7-1500** [Configuration](../sdex-suite/Controller_Connection_Configurations/Simatic_S7-1200_and_S7-1500_configuration.md)
- **Siemens Simatic S7-300 and S7-400** [Configuration](../sdex-suite/Controller_Connection_Configurations/Simatic_S7-300_and_S7-400_configuration.md)
- **Sinumerik 840D** [Configuration](../sdex-suite/Controller_Connection_Configurations/Sinumerik_840D_configuration.md)
- **Allen-Bradley PLC** [Configuration](../sdex-suite/Controller_Connection_Configurations/Allen-Bradley-PLC_configuration.md)
- **Fanuc CNC** [Configuration](../sdex-suite/Controller_Connection_Configurations/Fanuc_CNC_configuration.md)
- **Modbus TCP** [Configuration](../sdex-suite/Controller_Connection_Configurations/Modbus_TCP_configuration.md)
