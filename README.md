# **SDEX Suite** Product

## Introduction

The **SDEX Suite** product is a set of modules allowing to connect to controllers of different vendors.
The product is packaged as a Docker image.
The product consists of a webserver for configuration, a protocol driver to connect to a PLC and an OPC UA Server for data access.

 [**SDEX Suite**](sdex-suite/README.md) for Siemens, Allen-Bradley, Modbus TCP, FANUC CNC, and Sinumerik 840D controllers


# Configuration

The common configuration of the **SDEX Suite** product family is described in the [Configuration](common/configuration.md) section.

# Licenses

The **SDEX Suite** scope of delivery includes a time-limited and functionally unlimited demo mode.
The demo mode is started immediately once the product has been started without a valid license.
It will expire after 72 hours and the **SDEX Suite** stops working.  
To remove the time limitation of the demo mode the **SDEX Suite** must be licensed.
The **SDEX Suite** uses a floating license mechanism.
A working floating license server is required to have the **SDEX Suite** successfully licensed.  

Please see the [License README page](Licenses/README.md) for further details.

## Softing License

The license activation for Softing's **SDEX Suite** product is described at the [README page](Licenses/SoftingLicenseServer/README.md) of the Softing License Server.

### License Server Connection Configuration

Please see the [License Server Connection Configuration section](Licenses/README.md#license-server-connection-configuration) of the License README page for further details.


## Open Source Licenses

For the license information of the open source components used by the **SDEX Suite** product, please see the [Open Source page](Licenses/OpenSourceLicenses.md).


## Migration to SDEX Suite

For more information on how to proceed with the migration from **dataFEED edgeConnector Siemens**, **dataFEED edgeConnector 840D**, **dataFEED edgeConnector Modbus**, **dataFEED edgeConnector FANUC CNC**, **dataFEED edgeConnector Allen-Bradley PLC** variants to **SDEX Suite**, please see the [Migration page](migration/README.md).

**Note:**  The individual dataFEED edgeConnector variants (e.g., Siemens, 840D, Modbus, FANUC, and Allen-Bradley) are **deprecated** and no longer maintained. To ensure long-term support, compatibility with future updates, and access to the latest features, users are strongly encouraged to start the migration process to the unified **SDEX Suite** product as soon as possible.

**Important Migration Note:**

If you are running **an older version** of a dataFEED edgeConnector variant and plan to migrate, please ensure that your existing configuration is first upgraded to the latest available version of that specific variant. Only after confirming that your configuration works with **the latest variant version**, you should proceed with the migration to the unified SDEX Suite.

This step is necessary to avoid compatibility issues and to ensure a smooth transition of your settings.

## Deployments

The **SDEX Suite** can also be used via the **SDEX Suite Gateway** device. The required software, applications, and documentation are available on the [Softing website](https://industrial.softing.com/products/opc-opc-ua-software-platform/opc-server-middleware/sdex-suite.html?setRegion) under the **Downloads** tab, in the **Drivers & Software** and **Manuals & Documentation** sections.

### Version Compatibility

The following table shows the compatibility between SDEX Suite Gateway versions and adminUI versions:

| SDEX Suite Gateway version | Compatible adminUI version |
|----------------------------|----------------------------|
| 1.00                       | 1.20.1                       |
| 1.01                       | 1.30 (required)             |

To upgrade the gateway from version 1.00 to 1.01, follow the [update documentation](./SDEX%20Suite%20Gateway/update_to_sdex_suite_gateway_1_01.md).

> **NOTE:** Existing edgeGate devices should be upgraded to the latest device version. For instructions, follow the [edgeGate migration documentation](./SDEX%20Suite%20Gateway/migration_edgeGate_to_SDEX.md).
