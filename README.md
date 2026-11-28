# proxy-checker
Golang command to check a bulk list of HTTP proxies.

```bash
go build
./proxy-checker list.txt
```

`list.txt` holds one proxy per line. Each proxy is tested against `http://httpbin.org/ip`, up to 100 at a time, and the proxies that pass are written to `proxies.txt`.
