# SSH

## What it takes to mimic SSH believably

- check out `nmap` results (do a scan with version detection) for openssh vs dropbear vs some implementation with a library below

## Existing libraries / tooling

- Golang SSH server libraries
  - https://pkg.go.dev/golang.org/x/crypto/ssh
    - used in Gogs - https://github.com/gogs/gogs/blob/main/internal/ssh/ssh.go
  - https://github.com/gliderlabs/ssh