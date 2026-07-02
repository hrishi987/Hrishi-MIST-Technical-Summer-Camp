# Forensics

## Corrupted File
This file seems broken... or is it? Maybe a couple of bytes could make all the difference. Can you figure out how to bring it back to life?

### Solution
-opened file in hexedit, magic bytes hinted at jpeg, fixed header
- exported file with fixed bytes, converted to jpeg and opened

```
code goes here
```

### Flag
> picoCTF{r3st0r1ng_th3_by73s_31cc795d}

### Resources
[info](https://www.file-recovery.com/jpg-signature-format.htm)
https://hexed.it/