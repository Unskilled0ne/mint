> **Moved.** This guard is now `mint` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# mint

**Security tokens minted from UUIDv4 / `secrets`, not UUIDv1 — host-MAC and timestamp leakage proven blocked both ways in CI.**

A UUIDv1 is built from the host's **MAC address** and a high-resolution
**timestamp**. Use it as a password-reset id, an API key or a session token and
you leak the server's MAC and the exact creation time — and you make tokens
*ordered* and partly predictable, so an attacker who sees one can narrow down
others. A UUIDv4 is 122 bits of randomness with none of that structure. `mint`
extracts the MAC and time back out of a v1 token, then shows v4 carries neither —
on every push.

```
t = token_unsafe(node=HOST_MAC)            # a UUIDv1 token
recover_node(t) == HOST_MAC                 ─► True   → MAC LEAKED (the risk)
recover_time(t) > 0  &  version(t) == 1      ─► True   → timestamp leaked, ordered
token_safe()  → version 4; recover_node      ─► never the real MAC                → SAFE
5000 × token_safe()                          ─► all distinct (122-bit entropy)     → OK
```

## How it works

[`mint.py`](mint.py):

- **`token_safe()`** — `uuid.uuid4()`: random, no MAC, no timestamp. (For non-UUID
  tokens, `secrets.token_hex(16)` is equally good.)
- **`recover_node` / `recover_time`** — pull the embedded MAC and timestamp out of
  a v1 token with nothing but the standard library, as an attacker would.
- **`token_unsafe(node)`** — a UUIDv1 with an explicit `node` so the leak is
  deterministic in the tests; included only for the demo.

## Run it

Requires Docker.

```bash
bash tests/run_uuid.sh
```

Expected tail:

```
 mint uuid tokens: 8 passed, 0 failed
```

## Layout

```
mint.py            token_safe (uuid4) + recover_node/recover_time (the attack) + token_unsafe (the demo)
tests/test_mint.py the two-way proof (v1 leaks MAC+time and is ordered, v4 leaks neither and is unique)
tests/run_uuid.sh  runs it in a pinned Python image
.github/workflows/ CI: the UUID-token proof + shellcheck
```

## Limits (what this does and does not prove)

- **Version is about structure, not raw entropy source.** UUIDv4 uses the
  platform CSPRNG via `os.urandom`; it's the right default. For bearer tokens
  that aren't UUIDs, use `secrets.token_urlsafe`/`token_hex`, not `random`
  (companion `entropy` Mersenne-Twister repo).
- **Don't treat any UUID as a secret by itself.** A v4 is unguessable, but still
  store reset/session tokens hashed and expire them (companion `fuse` repo); use
  UUIDs as identifiers, not as proof of authorization (companion `warrant` repo).
- **UUIDv7 is fine where you *want* time-ordering** (database keys), but it
  deliberately encodes a timestamp — don't use it for tokens that must not reveal
  creation time.
- **`token_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
