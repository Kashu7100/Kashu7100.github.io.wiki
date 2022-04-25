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

## scp

Something I use fairly often when there is no connection possible between the two servers
```bash
scp -3 user@server1:/path/to/file user@server2:/path/to/file
```
* -3 Copies between two remote hosts are transferred through the localhost. Without this option, the data is copied directly between the two remote hosts. Note that this option disables the progress meter.