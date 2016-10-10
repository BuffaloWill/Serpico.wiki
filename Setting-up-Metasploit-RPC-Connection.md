The Metasploit RPC allows you to display hosts and vulnerabilities from the Metasploit database within Serpico. Once setup, you can automatically map vulnerabilities from a workspace into your Serpico report.

### Enable Vulnerability Mapping feature

1. Log in as an Administrator, Under the "Maintenance Menu" on the Left hand side of the screen, select "Modify Configuration"

2. Check the box labeled "vulnmap" and click "save".
[image]

3. Restart Serpico for changes to apply.

### Start Metasploit RPC server

1. On the system you have Metasploit installed on, issue the following command to start the Metasploit RPC service:

    sudo msfrpcd -U msfuser -P msfchangeme --ssl

For additional information or troublshooting, see the following wiki page: https://github.com/rapid7/metasploit-framework/wiki 

You must have MSF RPC working before moving on.

### Configure Metasploit connector in Serpico

1. Next access the report for which you want to configure the Metasploit RPC connector for.

2. On the Left hand side select "Additional Features"
[image]

3. Under Additional Features select "Configure a Metasploit RPC Connection"
[image]

4. Configure Metasploit RPC Settings:
[image]

5. To test the Metasploit connection, select "Hosts" under "Metasploit Data management" menu on the left (when editing a report). If hosts exist in your workspace, they will be displayed in Serpico. If you get an error double check Serpico can communicate with the msfrpcd listener.

### Automatically Map Vulnerabilities

Each Serpico finding you want anatomically mapped will have to have a CVE (or other supported ID) assigned to the finding. This is done by editing the finding in the findings database. More information on what IDs are supported can be found by clicking on the "Add new vuln mapping ID" button:
[image]

Once mappings exist, if your Metasploit workspace contains a vulnerability matching the mapping, the finding will be automatically added.

To automatically map findings, edit a report that has a Metasploit connection, then choose "Additional Features", and select "Auto Add Vulnerabilities from Metasploit DB":
[image]

