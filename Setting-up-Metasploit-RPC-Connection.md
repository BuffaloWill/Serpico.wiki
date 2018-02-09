The Metasploit RPC allows you to display hosts, services and vulnerabilities from the Metasploit database within Serpico. Once setup, you can automatically map vulnerabilities from a workspace into your Serpico report. The hosts and services in the metasploit database can also be used in your report, for exemple as an appendice.

### Enable Vulnerability Mapping feature

1. Log in as an Administrator, Under the "Maintenance Menu" on the Left hand side of the screen, select "Modify Configuration"

2. Check the box labeled "vulnmap" and click "save".
<kbd>[[images/enable_vulnmap.png]]</kbd>

3. Restart Serpico for changes to apply.

### Start Metasploit RPC server

1. On the system you have Metasploit installed on, issue the following command to start the Metasploit RPC service:

    `sudo msfrpcd -U msfuser -P msfchangeme --ssl`

For additional information or troublshooting, see the following wiki page: https://github.com/rapid7/metasploit-framework/wiki 

You must have MSF RPC working before moving on.

### Configure Metasploit connector in Serpico

1. Next access the report for which you want to configure the Metasploit RPC connector for.
<kbd>[[images/edit_report_1.png]]</kbd>
2. On the Left hand side select "Additional Features"
<kbd>[[images/addl_features_select_2.png]]</kbd>

3. Under Additional Features select "Configure a Metasploit RPC Connection"
<kbd>[[images/config_msf_connection_3.png]]</kdb>

4. Configure Metasploit RPC Settings:
<kbd>[[images/setup_workspace_4.png]]</kbd>

5. To test the Metasploit connection, select "Hosts" under "Metasploit Data management" menu on the left (when editing a report). If hosts exist in your workspace, they will be displayed in Serpico. If you get an error, double check that Serpico can communicate with the msfrpcd listener.  
<kbd>[[images/hosts_and_vulns.png]]</kbd>

Example of hosts information:  
<kbd>[[images/hosts_view.png]]</kbd>

Example of vuln information:  
<kbd>[[images/vulns_view.png]]</kbd>


### Automatically Map Vulnerabilities

Each Serpico finding you want anatomically mapped will have to have a CVE (or other supported ID) assigned to the finding. This is done by editing the finding in the findings database. More information on what IDs are supported can be found by clicking on the "Add new vuln mapping ID" button:

<kbd>[[images/addl_vuln_mapping_info.png]]</kbd>

Once mappings exist, if your Metasploit workspace contains a vulnerability matching the mapping, the finding will be automatically added.

To automatically map findings, edit a report that has a Metasploit connection, then choose "Additional Features", and select "Auto Add Vulnerabilities from Metasploit DB":

<kbd>[[images/auto_add_findings.png]]</kbd>

## Troubleshooting

* msfprcd without SSL is NOT supported. You must provide the --ssl switch when starting msfrpcd.
* Do not use "load msgrpc" within msfconsole, instead launch via the command line tool msfrpcd.
* Use only supported Ruby versions. (currently 2.1.5, other versions have been known to break msf rpc functionality)
* Before submitting an issue, make sure you have verified traffic with tcpdump/wireshark, and confirm your Ruby version.

## Reporting on Services from the Metasploit database

In your template you can

- Insert services that were discovered during the assessment :
```æreport/services/serviceæ ∞host∞ | ∞port∞ | ∞name∞ | ∞info∞```

- Insert hosts that were discovered during the assessment :
```æreport/services/serviceæ ∞address∞ | ∞os_name∞ | ∞info∞```

- Insert number of telnet port found into the template : 
```πcount(report/services/service/port[text()='23'])π```

- Test if a port was found, and display the test you usually do on this port :  
```†report/services/service/port[text() = '161']†```  
```We found SNMP services, so we did the following test on it :```  
```//your test```  
```¥```  

Here's the full data accessible :

¬report/hosts/host¬  
created_at  
addres  
mac  
namestate  
os_name  
os_flavor  
os_sp  
os_lang  
updated_at  
purpose  
info  
∆  

¬report/services/service¬  
host  
created_at  
updated_at  
port  
proto  
state  
name  
info  
∆  
