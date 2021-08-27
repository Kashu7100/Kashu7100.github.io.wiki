## generate private and public keys
```
ssh-keygen
```

`id_rsa` is the private key and `id_rsa.pub` is the public key.

## copy the public key to the remote server
* Linux shell
```
ssh-copy-id usr_name@host
```

* Windows Powershell
```
type $env:USERPROFILE\.ssh\id_rsa.pub | ssh host "cat >> .ssh/authorized_keys"
```

## ssh config
Going through one host (hoge1) to reach another server (hoge2)

```
Host host1
  HostName hoge1.com
  User [user]
  IdentityFile ~/.ssh/id_rsa

Host host2
  HostName hoge2.com
  User [user]
  IdentityFile ~/.ssh/id_rsa
  ProxyCommand ssh host1 -W %h:%p
```

```
Host abci
  HostName es
  User [user]
  IdentityFile ~/.ssh/id_rsa
  ProxyCommand ssh -i [pass] -W %h:%p %r@as.abci.ai
  ServerAliveInterval 15
```
## sshfs
A network filesystem client to connect to SSH servers 

* [linux](https://github.com/libfuse/sshfs)
* [windows](https://github.com/billziss-gh/sshfs-win)