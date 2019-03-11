```bash
$ brew install go@1.9  # version 1.9.7
```

The following message might occur:

* go@1.9 is keg-only, which means it was not symlinked into /usr/local,
because this is an alternate version of another formula.

Do

```bash
$ echo 'export PATH="/usr/local/opt/go@1.9/bin:$PATH"' >> ~/.bash_profile
```

# Trouble Shootings

## Ownership problem
```bash
$ sudo chown -R $(whoami) /usr/local/lib/pkgconfig
```