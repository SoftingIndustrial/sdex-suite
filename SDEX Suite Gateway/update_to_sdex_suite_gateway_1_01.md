# Updating SDEX Suite V1.00 to V1.01

## What changed

Starting with V1.01, the SDEX Suite Docker container runs as a **non-root user** by default. This follows the principle of least privilege and supports Softing's preparation for the EU Cyber Resilience Act (CRA) and IEC 62443.

In earlier versions the container ran as root (UID 0), so files and persistent Docker volume data were owned by root. File permissions must now be adjusted, which adminUI V1.30 does for you.

## Prerequisites

- An active Softing customer account (can be registered during download).
- If the gateway network has no Internet access, a separate PC with Internet access to download the files.

## Update procedure

Perform the steps in this order:

1. **Download** both installation files from the product page:
   - SDEX Suite Gateway | adminUI | Application File V1.30
   - SDEX Suite Gateway | Docker Image V1.01 (ARM_V7)
2. **Update adminUI to V1.30.** It sets the new permissions on all affected files and directories. (See the chapter *Updating adminUI*.)
3. **Update SDEX Suite to V1.01:**
   1. In adminUI, open the **Application** page.
   2. In the SDEX Suite section, click **[Update from file]**.
   3. Select the downloaded installation file and click **[Open]**.
   4. Wait until the installation on the device completes.