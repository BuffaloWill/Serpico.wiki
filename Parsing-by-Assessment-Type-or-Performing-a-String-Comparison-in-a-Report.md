Parsing by assessment type in a report is a common function. The meta language code to do this inside a report is:

```
¬report/findings_list/findings:::risk>3¬
† translate(assessment_type,$up,$low)=translate('External',$up,$low) †
FINDINGS
¥
∆
```

To perform the same function inside of a table:
```
æreport/findings_list/findings:::risk<5:::translate(assessment_type,$up,$low)=translate('external',$up,$low)æ ∞title∞
```

Overall the translate() function can be used for string comparison.