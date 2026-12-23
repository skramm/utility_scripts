# pdfforms2table

## Purpose

I use Moodle with the students so they can upload a pdf file holding forms with their answer to the questions.
When they are done, I can download an archive file from Moodle with all the files.

This script will then generate two csv files holding their answers for each question.
One will have the students name in lines and question answers in columns, the other one will be the same transposed
(students name in columns, question answers in lines).

Please note that the output file will only hold the required answers, not the questions.

A timestamped log file is generated in current folder, to trackdown eventual problems.

## Practical Example

Say you handout a pdf file holding forms.
The students fill them with their answers and upload the completed file into your Moodle instance.


## Technical

### Requirements
- `pdftk` (mandatory)
- `csvtool` (optional): used to produce the second output file, transposed from the first one  
https://linuxcommandlibrary.com/man/csvtool

### Steps:
Iterate on all the folders, and on each one:
  - if a filename has been asked for, used that one. Generate an error if not found.  
  If no filename was given as first argument, use the first pdf file found in the folder.
  - extract fields into a file named  `out_NAME.txt`
  - process that file with function `replaceEntities()` to replace html entities into utf8 characters, output into `out2_NAME.txt`.  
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
  - next, this file is processed by function `replaceEntities()` that will convert HTML entities by the corresponding Unicode character.
  - Finally, this file is processed by function `processData()` that will extract the values of `FieldName` and `FieldValue`, and store them into
  `/tmp/pdfforms2table/out3_NAME.txt`

All the generated files are the grouped together with the shell `paste command`.


