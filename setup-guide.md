# Home SOC Lab Setup Guide

## Environment

* VirtualBox
* Wazuh OVA
* Ubuntu Endpoint
* Kali Linux

## Configuration Steps

1. Imported Wazuh OVA into VirtualBox.
2. Created Ubuntu and Kali virtual machines.
3. Connected all VMs to the same network.
4. Installed and configured OpenSSH Server on Ubuntu.
5. Connected the Wazuh Agent to the Wazuh Server.
6. Enabled UFW firewall logging.
7. Installed Wireshark and captured SSH traffic.
8. Simulated failed SSH login attempts from Kali.
9. Verified alerts in the Wazuh Dashboard.

## Result

The Wazuh SIEM successfully detected SSH authentication failures and generated security alerts.
