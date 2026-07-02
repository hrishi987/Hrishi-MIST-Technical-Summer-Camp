# Forensics

## Secret of the Polyglot 
The Network Operations Center (NOC) of your local institution picked up a suspicious file, they're getting conflicting information on what type of file it is. They've brought you in as an external expert to examine the file. Can you extract all the information from this strange file?

### Solution
-used `file` on .pdf and found out its a .png image, converted it into the right file extension
-img contains incomplete flag
- saw pdf data in hex after IEND, converted back to pdf and got remaining part of flag

```
code goes here
```

### Flag
> picoCTF{f1u3n7_1n_pn9_&_pdf_90974127}

### Resources
`file, exiftool`

