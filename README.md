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
For `https`, see [below](#https).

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

## HTTPS

Consul can serve `https` itself, or [MitralS](https://github.com/anartz/MitralS), a proxy written in Blood, can do it in
front of a Consul that stays as it is:

```sh
./MitralS --home --name localhost,consul.home --to 127.0.0.1:8500 --port 8501 --dir keys
```

In the program, `tls.Unaudited` takes the place of `tls.Disabled`, and `allow_http` can go. For a public certificate that
is all. An authority of your own, such as the `keys/authority.pem` that MitralS makes, has to be named:

```blood
layer OnlyMine(pem: std.bytes.Bytes): std.sys.TlsRoots {
    fn system_roots() -> std.sys.RootSource fails { std.sys.IoError } { .Pem { bytes: pem.clone() } }
}

pub fn main() fails { consul.Error, std.sys.IoError } {
    let local = http.ClientFetchConfig { allow_private_ips: true }
    provide { std.sys.Host } {
        let pem = std.bytes.Bytes.from_vec(std.sys.Fs.read("authority.pem")?)
        provide { OnlyMine(pem), http.DnsLookup, tls.Unaudited, http.ClientFetch(local) } {
            announce(consul.Consul.new("https://localhost:8501")?)?
        }
    }
}
```

Two things to know. Blood's authors call their TLS unaudited and not for production, and MitralS uses the same one. And
whoever reaches MitralS reaches Consul: turn on Consul's access control before you open the port to other machines.

Measured on one machine, through MitralS: the program grows by 612,992 bytes, and the median `get` takes 0.94 to 0.97 ms.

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
./live http://127.0.0.1:8500 [TOKEN] [--roots=authority.pem]
```

Passes on Consul 1.21.4, and on 2.1.1 with access control on: over plain `http`, and over `https` through MitralS. On
1.21.4 also over Consul's own `https`. A server whose authority isn't in the list is refused.

## License

[MIT](LICENSE)
