```bash
$ brew install go@1.9  # version 1.9.7
```

# Trouble Shootings

## ```Error: The following directories are not writable by your user:``` occurs
```bash
$ sudo chown -R $(whoami) /usr/local/lib/pkgconfig
```
