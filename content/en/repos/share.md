---
title: "Library: share"
weight: 30
---

# The `share` package {#share}

Since [v0.3.0](https://github.com/go-theca/theca/releases/tag/v0.3.0) (v0.4.0
for `Format`, v0.5.0 for `Network`), the logic
of [`theca serve`]({{< relref "serve.md" >}}) is a library package,
`github.com/go-theca/theca/share`, so that a program other than the command line
(the [GUI]({{< relref "gui.md" >}}) imports it) can share a container. This page
is written from the
[README at tag v0.5.0](https://github.com/go-theca/theca/blob/v0.5.0/README.md)
(section "Sharing the files inside") and its
[CHANGELOG](https://github.com/go-theca/theca/blob/v0.5.0/CHANGELOG.md); where it
differs from the repository, the repository wins.

```go
s, err := share.Start(ctx, c, share.Options{
	Addr: "127.0.0.1:0", Name: "theca", Sync: 5 * time.Second, Mount: true,
})
if err != nil { // share.ErrNoFilesystem: no exFAT inside
	return err
}
fmt.Println(s.URL(), s.MountPath()) // smb://127.0.0.1:58738/theca /Volumes/theca
// <-s.Done() fires when a commit or the server fails; s.Err() says why.
err = s.Stop() // unmount, close the server, close the filesystem (idempotent)
c.Close()      // the caller closes the container, after Stop
```

## API {#api}

- `share.Start(ctx, c, Options{Addr, Name, Sync, Mount})` serves the exFAT inside
  an unlocked container over SMB on loopback and optionally mounts it.
- `URL`, `User` and `MountPath` describe the share. The password is a secret,
  never to be shown or logged: `RevealPassword` lends it as wiped bytes (see
  [below](#reveal)). **Breaking in v0.38.0 (below v1):** `Password() string`, deprecated
  since v0.37.0, is removed.
- `Done` and `Err`: a failed commit or server ends the share, and `Err` says why.
- `Stop` is idempotent: it unmounts, closes the server and closes the filesystem.
  It never closes the container; the caller does, after `Stop`.
- A container with no exFAT inside is refused with `share.ErrNoFilesystem`.
- **Breaking in v0.10.2 (below v1):** the `share.User` constant is gone. The
  account name is random per share: use `Share.User()` (the prefix is
  `share.UserPrefix`, then 8 random base32 characters).
- Only a loopback address is served, unless `Options.Network` is true (theca
  v0.5.0): then a non-loopback address is served with signing and encryption both
  required. `Share.Addr()` returns the address served.
- **Breaking in v0.5.0 (below v1):** `share.CheckAddr(addr string, network bool)`
  takes the network switch; without it a non-loopback address is refused.
- Since [v0.4.0](https://github.com/go-theca/theca/blob/v0.4.0/CHANGELOG.md),
  `share.Format(c)` makes a fresh container shareable: it lays the exFAT
  filesystem onto the container's volume, through the container. `theca create
  --fs exfat` uses it, and so can any front end that creates containers (the GUI's
  Create does). A volume too small is refused.

## Since v0.37.0: Reveal and RevealPassword {#reveal}

[v0.37.0](https://github.com/go-theca/theca/releases/tag/v0.37.0) adds two methods,
over go-fileshare/localshare v0.2.0 and go-fileshare/automount v0.2.0:

```go
if err := s.Reveal(); errors.Is(err, share.ErrNotMounted) { /* not mounted, or stopped */ }
s.RevealPassword(func(pw []byte) { show(string(pw)) }) // pw is wiped when the callback returns
```

- `Reveal()` opens the mounted share in the file manager (Finder, Files, Explorer).
  It returns `share.ErrNotMounted` when `Options.Mount` was false or after `Stop`.
- `RevealPassword(fn)` calls `fn` with a copy of the password, wiped when `fn`
  returns, so a front end can show it without keeping a Go string (a string cannot be
  wiped). `fn` is not called after `Stop`, and `Stop` waits for a running `fn`; do not
  call `Stop` from `fn`.
- `Password() string` was deprecated here and **removed in v0.38.0**: the share no
  longer keeps a string copy of its password. `theca serve --credentials-to` reads the
  password through `RevealPassword`. Not changed: the `--credentials-out` file still
  holds the password as a string, as its format requires.

## Since v0.35.0: a wrapper over localshare {#localshare}

Since [v0.35.0](https://github.com/go-theca/theca/releases/tag/v0.35.0), `share` is a
thin wrapper over
[go-fileshare/localshare](https://github.com/go-fileshare/localshare) v0.1.1. The
container stays in theca; `theca.Device(c)` lends it to localshare as a device
(read, write, size, sync, and no `Close`, so `Stop` still never closes the
container). The API above is unchanged, as are the `ErrNoFilesystem` and
`CheckAddr` messages, so the GUI needs no change. The account is still random per
share, network mode still requires signing and encryption, and the password is
never shown or stored. One consequence to know: a client flush now reaches the
container's `Sync`, so closing a file commits the container; the cost on many
small files is not measured.

Measured: `TestLiveRepeatedNetworkMounts` (real macOS mounts) passed 10 of 10. The
live test of several containers mounted at once is not yet measured on this
version, because the macOS Keychain refused access without a person at the
machine.

`theca serve` is a thin front over this package. Its behaviour is unchanged,
except that the address error now reads `address X: only a loopback address is
served` and a failed mount no longer prints the `serving` line first.
