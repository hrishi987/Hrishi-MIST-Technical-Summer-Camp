# Forensics

## Hidden in plainsight
You’re given a seemingly ordinary JPG image. Something is tucked away out of sight inside the file. Your task is to discover the hidden payload and extract the flag.

### Solution
- checked metadata , found a comment "c3RlZ2hpZGU6Y0VGNmVuZHZjbVE9", tried base64 decodin it
- got "steghide:cEF6endvcmQ=", decoded to get this "pAzzword"
- used steghide to get flag.txt

```
code goes here
```

### Flag
> picoCTF{h1dd3n_1n_1m4g3_67479645}

### Resources
