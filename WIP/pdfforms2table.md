# pdfforms2table

## Purpose

I use Moodle with the students so they can upload a pdf file holding forms with their answer to the questions.
When they are done, I can download an archive file from Moodle with all the files.

This script will then generate a csv file holding their answers for each question.

## Technical

### Requirements
- `pdftk` (mandatory)
- `csvtool` (optional): used to produce the second output file, transposed from the first one

### Steps:
- iterate on all the pdf files
- extract fields into a file named  `out_NAME.txt`
- process the file with function `replaceEntities()` to replace html entities into utf8 characters, output into `out2_NAME.txt`.
This produces a text file that looks like this:
```
---
FieldType: Text
FieldName: Q1.1
FieldFlags: 0
FieldValue: (STUDENT ANSWER)
FieldJustification: Left
---
FieldType: Text
FieldName: Q1.2
FieldFlags: 0
FieldValue: (STUDENT ANSWER)
FieldJustification: Left
---
...
```
- next, this file is processed by function `processData()` that will extract the 
values of `FieldName` and `FieldValue`.



