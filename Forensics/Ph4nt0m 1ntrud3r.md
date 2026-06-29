# Forensics

## Ph4nt0m 1ntrud3r
A digital ghost has breached my defenses, and my sensitive data has been stolen! 😱💻 Your mission is to uncover how this phantom intruder infiltrated my system and retrieve the hidden flag.

To solve this challenge, you'll need to analyze the provided PCAP file and track down the attack method. The attacker has cleverly concealed his moves in well timely manner. Dive into the network traffic, apply the right filters and show off your forensic prowess and unmask the digital intruder!
### Solution
- saw certain packets had variable lengths, filtered those using "!(frame.len == 48)" and sorted by time, each packet had text in b64 format
- found all b64 strings, decoded and arranged in logical format to get flag

```
code goes here
```

### Flag
> picoCTF{1t_w4snt_th4t_34sy_tbh_4r_f318db22}

### Resources
[info](https://www.file-recovery.com/jpg-signature-format.htm)
https://hexed.it/