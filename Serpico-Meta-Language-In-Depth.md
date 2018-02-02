### Meta language In-Depth
Here is the list of characters used:

__Ω__ - A simple substitution variable.

```
ΩFULL_COMPANY_NAMEΩ

renders as:
Acme Corporation
```

__§__ - A User Defined Variable. These can be added by the user through UI. A user defined variable is very useful for adding your own variables to a report. Please note that the name you chose for your user defined variable needs to be lower cased.  
```
§my_executive_summary§

renders as:
Whatever the user has placed in the UI.

```

__¬__ - for each

```
¬finding¬
STUFF
∆

Renders as a for loop for every finding and prints 'STUFF' in each loop. 
```

__π__ - Substituition variable inside of for loops. Do not use Ω inside of a for loop.

```
¬report/findings_list/findings¬
πtitleπ
∆

Renders the finding title for every finding in the findings_list of the report.
```

__NOTE__: You can use multiple if statements with for:
```
¬report/findings_list/findings:::DREAD_TOTAL<50:::DREAD_TOTAL>30¬
πtitleπ
∆

# This is read as:
for each finding
if dread_total is less than 50
if dread_total is greater than 30

print title

close for loop and both if's

```


__æ__ - for each loop for table rows only

__:::__ - is used for if statements within the row

```
æreport/findings_list/findings:::DREAD_TOTAL>35æ

Renders a new table row every finding with a DREAD total greater than 35.
```

__∞__ - Substituition variable inside of a for loop inside of a table. Only used in a table.
```
æreport/findings_list/findings:::DREAD_TOTAL>35æ ∞title∞

Renders a new table row with the title for every finding with a DREAD total greater than 35.
```
**NOTE**: You can create multiple lines inside of a table element with the for loop. For example to list the affected_hosts for a finding inside of a table:

æreport/findings_list/findings:::DREAD_TOTAL>35æ 

|title|affected hosts|
|--------|-----------|
|∞title∞|¬affected_hosts/paragraph¬π.π∆|


__†__ - if conditional
```
† DREAD_SCORE > 1 †
HELLO WORLD
¥

Renders a HELLO WORLD if the DREAD_SCORE is > 1
```

__µ__ - Initiates choose/when structure

__ƒ__ - The when value in a choose/when

__å__ - Ends the choose/when not in a for-each

__≠__ - Ends the choose/when inside of a for-each


```
¬overview/paragraph¬ 
µCONDITIONALµ π.π
ƒcodeƒ π.π
ƒitalicsƒ π.π
÷ π.π ≠

This will take each paragraph from the overview section of the finding. 
If the paragraph is labelled as code then the paragraph will be formatted as code. 
The "." above means the paragraph variable from the 'overview/paragraph' for loop. 

```

__∆__ - End for each

__¥__ - End if statement

### String Comparison

__√__ - String Comparison Operator. Detail here: https://github.com/SerpicoProject/Serpico/wiki/Parsing-by-Assessment-Type-or-Performing-a-String-Comparison-in-a-Report

### Inserting Screenshots
__ツ__ - Inserts uploaded screenshot. If you uploaded an attachment named "logo.png", you can write ツlogo.pngツ in your report, and the screenshot will be inserted.

### UDV Formatting
Formatting can also be applied to a UDV. For example, say my UDV is called appendix:
```
¬report/udv¬
¬appendix/paragraph¬ 
µCONDITIONALµ π.π
ƒcodeƒ π.π
ƒitalicsƒ π.π
÷ π.π ≠
∆
```

### Finding Components 

The following are the components of a finding that are accessible. For example in:
```
¬report/findings_list/findings¬
πtitleπ
∆
```
Attribute List:
```
title
damage
reproducability
exploitability
affected_users
discoverability
effort
type
dread_total
cvss_total
overview
poc
remediation
notes
assessment_type
references
risk
affected_hosts
presentation_points
assessment_end_date
assessment_start_date

For CVSSv2, CVSSv3:
c2_vs - CVSSv2 vector string
c3_vs - CVSSv3 vector string
```

### Example Sets

Here are some example markup for pulling information into your reports.

For CVSS Ratings:

```
¬report/findings_list/findings:::cvss_total>=9¬
```

This will create a repeating table of findings that have a cvss_total over 9 (Critical) Rating.

```
¬report/findings_list/findings:::cvss_total>=7:::cvss_total<9¬
```

This will create a repeating table of findigns that have a cvss_total from 7 to 9 (High) Rating.

To filter what type of findings you want displayed, here is a more advanced listing of findings:

```
¬report/findings_list/findings:::cvss_total>0:::cvss_total<4:::translate(type,$up,$low)!=translate('Administrative',$up,$low):::translate(type,$up,$low)!=translate('Technical',$up,$low):::translate(type,$up,$low)!=translate('Physical',$up,$low)¬
```

This would list all the CVSS findings that are from 0 to 4 (Low) and filter out findings that are listed under the category of Administrative, Technical, or Physical.

### Reporting Components 

The following are the components of a report that are accessible. For example, ΩFULL_COMPANY_NAMEΩ.
```
consultant_name
consultant_company
consultant_phone
consultant_email
contact_name
contact_phone
contact_email
contact_city
contact_address
contact_zip
full_company_name
short_company_name
company_website
```

### Variables in Headers/Footers of a document

The following meta characters are supported in the header or footer of a document:
```
Ω
§
```