# AGENTS.md — colly-proxyhat

Colly `SetProxyFunc` rotator (`collyproxyhat.New`, `NewContext`, `ProxyFunc()`).

- Install: `go get github.com/ProxyHatCom/colly-proxyhat` (Go >= 1.21). Works with `github.com/gocolly/colly/v2`.
- Credentials (any one way): `PROXYHAT_API_KEY` (auto-picks an active sub-user, or `PROXYHAT_SUBUSER` to name one) or `PROXYHAT_USERNAME` + `PROXYHAT_PASSWORD` (sub-user gateway login).
- Gateway: `gate.proxyhat.com` — HTTP `8080`, SOCKS5 `1080` (this Go package emits `socks5://`, which already sends the hostname to the gateway).
- Targeting lives in the proxy username: `-country-xx[-region-r][-city-c][-sid-<hex>-ttl-<dur>][-filter-<tier>]`. Docs: https://docs.proxyhat.com/connecting

## Traps
- City is only valid together with region (e.g. region `california`, city `los_angeles`); this package returns an error otherwise.
- One session id (sticky IP) per worker. A single sid saturates at ~4-5 parallel tunnels. For search/scraping at volume rotate (no sid).
- Traffic is counted in decimal bytes: 1 GB = 10^9 bytes (not 1024^3).
- Auto-pick only uses sub-users that are `lifecycle_status: active`, not provisioning, not suspended, and (when `is_traffic_limited`) under their limit; `traffic_limit: 0` on a limited sub-user means no traffic.
- Never hard-code or log credentials.

## Develop
`go build ./... && go vet ./... && go test ./...` (run in `golang:1.24`).
