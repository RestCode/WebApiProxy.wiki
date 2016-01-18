You can get the whole API definition with a simple `GET` request. Simply call the defined proxy endpoint (`api/proxies` by default) including the `X-Proxy-Type` header as "metadata"

```curl
curl -H "X-Proxy-Type:metadata" http://awesome.net/api/proxies
```