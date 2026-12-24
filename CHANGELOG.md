# Changelog

eider-rpc's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.1

- **gRPC client: a call that the server ends before the request is sent gives the server's status (eider-lang#278).** A server may answer without reading the request (an unknown method, a refused call): it sends the status and stops the request with RST_STREAM NO_ERROR (RFC 9113 section 8.1). When that arrived before the client's first message, the call failed with `INTERNAL: the stream is closed for sending` instead of, say, `UNIMPLEMENTED`; it depended on timing, so it showed on a loaded machine. `unary` and `server_stream` now go on to read the answer. `Call.send` on a call the server has ended returns the call's status when that is an error, and `Ok` when the server ended it with OK (the message is dropped; `recv` and `close_and_recv` give the reply). Sending after `close_send` is an error as before.
- Needs eider-http 0.10.2, whose HTTP/2 client no longer hangs when it is dropped without `close()` and also keeps an early answer.

## 0.10.0

- **`service.mount_trait`: a service trait is mounted without a registration (eider-lang#154).** `service.mount_trait(inout table, "billing", svc)` with `svc: dyn Billing` reads the trait's methods by comptime reflection (`methods(dyn Billing)`, new in Eider 0.10) and registers each as `<prefix>.<name>`: a method without parameters as `add_none`, one with a record parameter as `add_json`. `impl service.Service` and `service.mount` stay for methods of other shapes. The client stub is still written by hand (reflection calls methods, it does not declare a type that implements a trait).

## 0.9.0

- **examples/kvstore is a full service `main` (eider-lang#152).** Its settings are a record read by `std/config` (`config.schema`/`config.read`: `KVSTORE_PORT`, `KVSTORE_LOG`, `KVSTORE_PROFILING`, or `--port`, `--log`, `--profiling`; a bare port still works), it logs JSON lines with eider-logging, and it drains on SIGTERM/SIGINT through `std/service` (`cancel_on_term`) with `sysexits` codes. `KVSTORE_PROFILING` is now `true`/`false` (it was `1`). docs/guide.md section 6 shows the pattern.

## 0.8.2

Needs eider-http 0.8.3, eider-json 0.8.1 and eider-proto 0.8.1. The 0.8.0 releases of those name `std/serial`, which Eider 0.8.1 removed, so a program that got them only through eider-rpc 0.8.1 did not build on Eider 0.8.1 or later. No source changes.

## 0.8.1

For Eider 0.8.1: `std/serial` is now `std/serialization` and the attribute `@[serial(...)]` is `@[serialization(...)]` (#207; the old names are removed, no alias). Sources that name the module or the attribute are migrated; nothing else changes.

## 0.8.0

For Eider 0.8: the version and the `eider` series move to 0.8 with the toolchain; no source changes.

## 0.7.3

Needs eider-http 0.7.8. No change to rpc itself: eider-http 0.7.8 fixes a client race in which a gRPC call to a grpc-go server could fail with "the peer reset the stream (NO_ERROR)" (the server resets the stream after its trailers; about 1 call in 100).

## 0.7.2

gRPC and Connect alongside JSON-RPC (eider-rpc#3). Docs: docs/grpc.md. **Needs Eider 0.7.10 or later** (`scripts/env.sh` refuses an older toolchain), eider-http 0.7.7 (HTTP/2) and eider-proto 0.7.0.

- **`rpc/def`**: a service defined once (`service`, `unary`, `server_stream`, `client_stream`, `bidi`) with a `Codec` per message type (protobuf and JSON), `Ctx`, `Status` and the gRPC status codes; `mount_jsonrpc` serves its unary methods on a JSON-RPC table.
- **`rpc/grpc`**: gRPC over `http/h2`, server (`handler`, `middleware` for `server.Config.h2_wrap`) and client (`channel`, `unary`, `server_stream`, `client_stream`, `bidi`): framing, trailers and trailers-only errors, metadata (`-bin`), `grpc-timeout` and deadlines, cancellation, any connected duplex (also the `Client` of `h2.accept_client`). Compression off.
- **`rpc/connect`**: the Connect protocol: unary (JSON and protobuf bodies, any HTTP version) and streaming (`application/connect+json` / `+proto` envelopes and the end-stream message: server-streaming over HTTP/1.1, all four kinds over HTTP/2 with `connect.middleware`).
- **gRPC compression** (gzip, per message, with decompression limits) and **resilience**: `grpc.dial_channel` (reconnects when the connection has ended), `Channel.with_retry` (unary calls after `UNAVAILABLE`), `grpc.keepalive`.
- **`rpc/reflection`**: gRPC server reflection (`v1` and `v1alpha`), from the descriptors the generated modules carry (`add_descs`): grpcurl lists, describes and calls a service with no `.proto` files.
- **`rpc/gen`** and `examples/protoc_grpc`: handler records, `<service>_service` and typed clients generated from `.proto` services.
- Tested without another language (`tests/grpc_test`, `grpc_wire_test`, `grpc_upgrade_test`, `stubs_test`, `control_test`, which serves BuildKit's real Control service) and against grpcurl, grpc-go (client and server) and curl (`tests/grpc_interop.sh`).
- **Capabilities:** a package that imports `rpc/grpc` (or `rpc/connect`'s streaming) also grants `rpc` `threads`; one that imports only `rpc/jsonrpc` does not (its examples/kvstore grants it anyway because the package's grants are per package, so `eider-pkg fetch` asks for it). New dependencies: `[deps.proto]` (eider-proto, pure) and `[deps.compression]` (`io`, `clock`, as eider-http grants it).

## 0.7.1

For Eider 0.7 (`eider = "0.7"`). A breaking move, before 1.0 (eider-rpc#2, partly):

- The client is in modules of its own, so that the server side has no `uses`: `rpc/client` has `call`, `notify`, `request_body`, `parse_reply` and `Reply` (`Value`, `Fault`), formerly in `rpc/jsonrpc` (`import rpc.client as rpcclient`; eider-http has a `client` module too); `rpc/remote` has the typed client `Remote` (`remote.new(addr, target)`, formerly `service.remote`) and `TRANSPORT_ERROR`, formerly in `rpc/service`. `service.encoded` is public. `rpc/jsonrpc` and `rpc/service` no longer import `http.client` or `std.time`.
- The compiler now holds a program that imports only `rpc.jsonrpc` and `rpc.service` to no grant for rpc (checked: a server-only `main` compiles with `uses = []`). It is not enough for `eider fetch`: eider-pkg computes a dependency's grant over every module of the package, so `[deps.rpc]` still needs `uses = ["net", "io", "clock"]` in eider.lock until eider-lang#60 (grants per imported module) lands or the client moves to a package (a repository) of its own. eider-rpc#2 stays open for that.

## 0.7.0

For Eider 0.7 (`eider = "0.7"`). Requires eider-http and eider-json 0.7.0. Nothing else changed.

## 0.6.0

For Eider 0.6 (`eider = "0.6"`). Requires eider-json 0.6.0 (`std/serial` support).

- Method parameters and results are `serial.Deserialize` and `serial.Serialize` types (`@[derive(Serialize, Deserialize)]`), not `json.Decode` and `json.Encode`. A bad parameter is `-32602` with the serializer's path and message (`amountCents: expected a u32, the number is out of range`; no `$.` prefix).

## 0.5.0

For Eider 0.5 (`eider = "0.5"`). Requires eider-http and eider-json 0.5.0. rpc/service is partial: eider-rpc#1 stays open (the per-method registration and stub are hand-written until trait reflection, eider-lang#154; Connect is not done).

- rpc/service (eider-rpc#1, partly): typed methods over eider-json's derived codecs
  (`Registry.add_json`, `add_value`, `add_none`; named or positional parameters mapped onto a
  record), services as traits with `Service`/`mount`, and `Remote`, a client that can implement
  the same trait. The per-method registration and stub are hand-written until trait
  reflection exists (eider-lang#154); Connect is not done.
- `Table.add_bytes`.

## 0.4.0

For Eider 0.4 (`eider = "0.4"`). Requires eider-http and eider-json 0.4.0. Nothing else changed.

## 0.3.0

For Eider 0.3 (`eider = "0.3"`): every plain string literal interpolates (eider-lang U29), so
the literals with braces here are raw strings or have their braces doubled. Requires eider-http and eider-json 0.3.0.

- examples/kvstore uses eider-json's derived codecs (eider-json 0.3.0): `math.add` and
  `math.div` decode named parameters with a derived decoder (a member other than `a` and `b`
  is "Invalid params", with its path in the data), and the new `kv.stats` writes its result
  with a derived encoder.

## 0.2.0

For Eider 0.2 (`eider = "0.2"`): eider-lang's 0.2 builds programs only through LLVM (clang
17 or newer; U23) and bootstraps the compiler from a WebAssembly seed (seed/eiderc.wasm; U24).
scripts/env.sh recognises such a checkout (seed/eiderc.wasm, or seed/eiderc.c before).
Nothing else changed.

## 0.1.3

The scripts find the Eider toolchain through `eider` (eider-lang#133) instead of a fixed
eider-lang checkout: scripts/env.sh takes `$EIDER_TOOLCHAIN` (a toolchain directory or an
eider-lang checkout; eider-lang's scripts/check-tools.sh sets it to its checkout), else the
toolchain `eider toolchain show --json` names for this repository's `eider = "0.1"` (the
newest installed 0.1 release), else stops with exit 2 and says to install `eider`
(install.sh). eiderc and eider-pkg run through `eider` with that toolchain (`eider eiderc`,
`eider eider-pkg`), or directly when `eider` is not on the PATH. `EIDER_ROOT` and
`EIDER_LANG` no longer choose the toolchain, and `../eider-lang` is no longer the default.
The pinned `.vendor/<name>` fallback for a dependency applies when the toolchain is an
eider-lang checkout. Tested with the released Eider 0.1.0 and with eider-lang main. No
change to the library's code.

## 0.1.2

scripts/env.sh takes a dependency that has no `EIDER_<NAME>` and no sibling checkout from the
toolchain's pinned release in `$EIDER_ROOT/.vendor/<name>` when eider-lang's `vendor.lock`
pins it (its `scripts/vendor.sh fetch <name>` fetches and hash-checks it on first use), else
from its repository. The toolchain's old `vendor/` is no longer looked at (eider-lang #130 and
#124; no backwards compatibility). No change to the library's code.

Needs an Eider 0.1 toolchain; the pinned copy needs one with `vendor.lock` (eider-lang #122),
and without one a dependency comes from a sibling checkout or the network.

## 0.1.1

Imports in the dotted form (eider-lang C8.26, issue #91): `import std.bytes`, `import json`,
`import http.client`, and this package's module as `import rpc.jsonrpc` (instead of
`import "rpc/jsonrpc"` or `"../jsonrpc.ei"`), in the code, the tests, examples/kvstore
(`import kvstore.kv`), the README, docs/guide.md, docs/jsonrpc.md and the program
scripts/build.sh generates to check every module.

Needs an Eider 0.1 toolchain whose compiler knows dotted imports (the eider-lang commit after
the next seed); an older 0.1 compiler stops at the first dotted import (E0001).

Also since 0.1.0: examples/kvstore changes its store in place with `sync.Lock.modify`
(eider-lang C320, issue #90).

## 0.1.0

The first release, for Eider 0.1: eider-lang's `http/jsonrpc` (packages/http) and
`examples/kvstore`, with their history, made a package of their own.

- `rpc/jsonrpc` (also `import "rpc"`): JSON-RPC 2.0 over HTTP on eider-http 0.1.0 and
  eider-json 0.1.0 (git dependencies). The module is unchanged apart from its imports.
- examples/kvstore imports `rpc/jsonrpc`, depends on this package by path and on http and
  json by git.
- docs/jsonrpc.md (the JSON-RPC parts of eider-lang's docs/services.md) and docs/guide.md
  (the JSON-RPC half of eider-lang's Services guide).
- `VERSION`, `eider = "0.1"`, `scripts/build.sh` and `scripts/test.sh` against an eider-lang
  checkout (`EIDER_ROOT`), refusing a toolchain of another MAJOR.MINOR, with
  `EIDER_PKG_OVERRIDE` set for sibling checkouts (scripts/env.sh).
- `scripts/version.sh` (`check`, `sync`): eider.toml agrees with VERSION; eider-lang's
  `scripts/version.sh check-siblings` and `bump` drive it.
