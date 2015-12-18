You may use `totp-cth-cli test` to enter test mode, in which you are allowed in input a time value manually to test if the codes are correctly generated.

How to test?
------------

```
cth451@cth-linux-desktop:~$ totp-cth-cli test
Using 12345678901234567890 as decoded key.
timeStamp in seconds:13451
counter:00000000000001C0
hmacHash:76277b5a1593a470653681eb24f56a704e751a47
TOTP:	681281
Expire:	19 seconds before expiration.
cth451@cth-linux-desktop:~$ 
```

Here are the sample values. The decoded key is `12345678901234567890` (`GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ` base32 encoded)

| Seconds       | Counter            | TOTP     |
| ------------: | ------------------ | -------- |
| 13451         | `00000000000001C0` | `681281` |
| 1111111109    | `00000000023523EC` | `081804` |
| 1111111109    | `00000000023523EC` | `081804` |
| 1234567890    | `000000000273EF07` | `005924` |