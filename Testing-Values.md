You may use `totp-cth-cli test` to enter test mode, in which you are allowed in input a time value manually to test if the codes are correctly generated.

How to test?
------------

<a href="https://asciinema.org/a/du8octzdukveixoit1vs960t9" target="_blank"><img src="https://asciinema.org/a/du8octzdukveixoit1vs960t9.png" width="589"/></a>

Here are the sample values. The decoded key is `12345678901234567890` (`GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ` base32 encoded)

| Seconds       | Counter            | TOTP     |
| ------------: | ------------------ | -------- |
| 13451         | `00000000000001C0` | `681281` |
| 1111111109    | `00000000023523EC` | `081804` |
| 1111111109    | `00000000023523EC` | `081804` |
| 1234567890    | `000000000273EF07` | `005924` |