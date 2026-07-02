# Forensics

## Rogue Tower
A suspicious cell tower has been detected in the network. Analyze the captured network traffic to identify the rogue tower, find the compromised device, and recover the exfiltrated flag.

### Solution
- filtered "udp.port == 55000" as mentioned in hint, found rogue tower's cell id `UNAUTHORIZED-TEST-NETWORK PLMN=00101 CELLID=92058 `

- got `IMSI:310410308555787` from http packet, varying part of imsi was the xor key, found thru trial and error
- xor'd the base 64 string split thru multiple http packets to get flag
```
code goes here
```

### Flag
> picoCTF{r0gu3_c3ll_t0w3r_dbc40831}

### Resources
