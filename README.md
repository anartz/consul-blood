# consul

A [Consul](https://developer.hashicorp.com/consul) client for Blood: key-value store, locks, service registration, health
and blocking reads. No C code of its own; every request goes through the `http.Client` you provide.

```blood
namespace app

fn announce(c: consul.Consul) needs { http.Client } fails { consul.Error } {
    c.register(name: "web", port: 8080, check: .Some(.Ttl(30)))?
    c.report("web", .Passing, "")?
    for i in c.healthy("web")? { c.put("seen/${i.id}", i.address)? }
}

pub fn main() fails { consul.Error } {
    let local = http.ClientFetchConfig { allow_http: true, allow_private_ips: true }
    provide { std.sys.Host, http.DnsLookup, tls.Disabled, http.ClientFetch(local) } {
        announce(consul.Consul.new("http://127.0.0.1:8500")?)?
    }
}
```

`http`'s own default refuses plain `http` and private addresses, which is where most Consul agents live, hence `local`.
For an `https` address, provide a real `tls.Tls` layer instead of `tls.Disabled`.

## Install

```sh
blood pkg add github:anartz/consul-blood@v0.1.0 --name consul
```

`blood` prints the `caps` and `Grant`s that `http` needs; copy them into your `package.blood` and run it again. Add `http`
and `tls` the same way. Needs Blood 0.0.30.

## What it does

| | |
|---|---|
| Keys | `get` `put` `delete` `list` `keys` `delete_all` |
| Only if unchanged | `put_if` `delete_if` |
| Locks | `create_session` `renew_session` `destroy_session` `acquire` `release` |
| Services | `register` `deregister` `report` `healthy` `services` |
| Wait for a change | `watch` `watch_healthy` |
| Cluster | `leader` |

Not covered: ACL management, Connect, prepared queries, transactions, events and snapshots.

## Safety

- **Names cannot climb.** Consul tidies paths after decoding them: asked to write `a/../b`, version 2.1 writes `b`. So keys,
  service names and ids with empty, `.` or `..` parts are refused before anything is sent.
- **Tokens stay private.** `with_token` refuses a plain `http` address on another machine. Errors never hold the token, the
  address or the query, so they are safe to log.
- **No accidents.** `delete_all("")`, which would empty the store, and `delete_if` at version 0, which Consul reads as no
  condition, are refused.

## Tests

`blood test` runs offline. To check against a real server, which only touches `blood-live` keys and services:

```sh
blood build live.main -o ./live
./live http://127.0.0.1:8500 [TOKEN]
```

Passes on Consul 1.21.4, and on 2.1.1 with access control on, both over plain `http`. Not tested over `https` yet.

## License

[MIT](LICENSE)
