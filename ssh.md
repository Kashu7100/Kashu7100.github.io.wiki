<details close>
<summary><h2>SSH Setup Guide</h2></summary>

Secure Shell (SSH) is a cryptographic network protocol used for secure communication between a client and a server. Here's a brief guide on how to set up SSH.

## 1. Generating SSH Keys

SSH keys are a pair of cryptographic keys that can be used to authenticate to an SSH server as an alternative to password-based logins. A private key, which is secret, and a public key, which is shared.

### Command

```shell
ssh-keygen
```

### Details

- `id_rsa`: Your private key.
- `id_rsa.pub`: Your public key.

- Always keep your private key (`id_rsa`) secure and never share it.
- Ensure that the SSH key permissions are secure. Your private key should be readable/writable only by the user, and the public key can be readable by others.
- The SSH config file should be well secured, as it contains sensitive connection details.

## 2. Copying the Public Key to the Remote Server

Once the SSH Key has been generated, the next step is to place the public key on the virtual server that we want to use.

### For Linux Shell

```shell
ssh-copy-id [user_name]@[host]
```

### For Windows Powershell

```powershell
type $env:USERPROFILE\.ssh\id_rsa.pub | ssh [host] "cat >> .ssh/authorized_keys"
```

## 3. Creating SSH Config

You can create an SSH config file to make it easier to connect to your remote servers. The SSH config file allows you to define specific settings, usernames, and keys to use when connecting to a specific server.

### Example 1: Simple Host Configuration

```shell
Host host1
  HostName hoge1.com
  User [user]
  IdentityFile ~/.ssh/id_rsa
```

### Example 2: Connecting Through a Proxy Host

```shell
Host host2
  HostName hoge2.com
  User [user]
  IdentityFile ~/.ssh/id_rsa
  ProxyCommand ssh host1 -W %h:%p
```

### Example 3: With Additional Options for ABCI

```shell
Host abci
  HostName es
  User [user]
  IdentityFile ~/.ssh/id_rsa
  ProxyCommand ssh -i [pass] -W %h:%p %r@as.abci.ai
  ServerAliveInterval 15
```

## 4. Useful VS Code Extension for SSH

### Remote - SSH

The [Remote - SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) extension in Visual Studio Code allows you to open any folder on a remote machine using SSH and work with it as if it were local.

### Key Features

- Edit, write, and debug code on a remote machine.
- Work on your local machine and build/test your code in a remote environment.


</details>

### `rsync`

**Overview**: `rsync` (remote sync) is a utility for efficiently transferring and synchronizing files across computer systems, by checking the timestamp and size of files.

**Usage**:

```shell
rsync [options] source destination
```

**Basic Options**:
- `-a, --archive`: Archive mode, which ensures that symbolic links, devices, attributes, permissions, ownership, etc. are preserved.
- `-v, --verbose`: Increase verbosity.
- `-z, --compress`: Compress file data during the transfer.
- `--delete`: Delete extraneous files from the destination directory.
- `-r, --recursive`: Recursively copy entire directories.
- `-e ssh`: Specify the SSH as the shell to use for the data transfer.

**Example**:

```shell
rsync -avz source_directory/ destination_directory/
```

### `scp`

**Overview**: `scp` (secure copy) is a command-line utility that allows you to securely copy files and directories between two locations.

**Usage**:

```shell
scp [options] source [source...] [user@]host:destination
```

**Basic Options**:
- `-r`: Copy directories recursively.
- `-p`: Preserves modification times, access times, and modes from the original file.
- `-q`: Quiet mode, disables the progress meter and warning messages.
- `-C`: Enable compression.

**Example**:

```shell
scp -r source_directory destination_directory/
```

when there is no connection possible between the two servers:
```bash
scp -3 user@server1:/path/to/file user@server2:/path/to/file
```

- `-3`: Copies between two remote hosts are transferred through the localhost. Without this option, the data is copied directly between the two remote hosts. Note that this option disables the progress meter.

### `sftp`

**Overview**: `sftp` (Secure File Transfer Protocol) is a secure protocol for transferring files over a secure shell (SSH) data stream. Unlike `scp`, `sftp` provides an interactive interface, similar to that of FTP, to navigate and manipulate remote files.

**Usage**:

```shell
sftp [options] [user@]host[:file ...]
```

**Basic Commands**:
- `get`: Download file from the remote system to the local system.
- `put`: Upload file from the local system to the remote system.
- `ls`: List files in the remote directory.
- `lls`: List files in the local directory.
- `cd`: Change directory on the remote system.
- `lcd`: Change directory on the local system.
- `mkdir`: Create directory on the remote system.
- `rmdir`: Remove directory on the remote system.
- `rm`: Remove file on the remote system.

**Example Session**:

```shell
sftp [email protected]
sftp> cd remote_directory
sftp> get remote_file
sftp> put local_file
sftp> exit
```

<details close>
<summary><h3>Comparison: `rsync`, `scp`, and `sftp`</h3></summary>

- **Security**: All three commands (`rsync`, `scp`, and `sftp`) provide secure file transfer capabilities over SSH.
  
- **Use-case**:
  - **`rsync`**: Ideal for synchronizing files/directories, minimizing data transfer by only transferring new or changed content.
  - **`scp`**: Useful for quickly and securely copying files or directories to/from remote systems.
  - **`sftp`**: Suited for secure, interactive file transfer sessions, allowing navigation and manipulation of file systems on both local and remote systems.
  
- **Interactivity**:
  - **`rsync`** and **`scp`**: Non-interactive, typically used for scripting or one-off transfers where no user interaction is needed.
  - **`sftp`**: Interactive, allowing users to navigate and manipulate files on both local and remote systems during the session.
  
- **Performance**:
  - **`rsync`**: Can be more efficient than the others due to its differential copying capabilities.
  - **`scp`** and **`sftp`**: May transfer the entire file, even if parts of it haven’t changed, which could be less efficient for large or numerous files.

- **File Manipulation**:
  - **`rsync`** and **`scp`**: Primarily used for copying and do not support file operations like delete, rename, etc. on the remote system.
  - **`sftp`**: Supports various file operations like delete, rename, make directory, remove directory, etc.

Each tool is suited for different scenarios: `rsync` for efficient synchronization, `scp` for quick and secure copying, and `sftp` for interactive file management and transfer.

</details>

### `sshfs`
`sshfs` (SSH File System) is a filesystem client that allows you to mount a remote filesystem through SSH. In other words, `sshfs` enables you to access files and directories on a remote server as if they were local, using the secure shell protocol (SSH) to ensure that the connection is secure and encrypted.

### Key Characteristics

- **Security**: All communication between the local and remote system is encrypted using SSH.
  
- **Ease of Use**: Remote directories are mounted as local directories, allowing you to navigate and manipulate files using local file management tools and commands.

- **Network Efficiency**: `sshfs` uses SFTP (SSH File Transfer Protocol), which allows for secure file transfer.

### Basic Usage

#### Install `sshfs`

- On Ubuntu/Debian:

  ```shell
  sudo apt-get install sshfs
  ```
  
#### Mount a Remote Directory

To mount a remote directory, you use the `sshfs` command followed by the remote user and host, the remote directory, and the local directory where you want to mount the remote files.

```shell
sshfs [user@]host:[remote_directory] [local_mount_point] [options]
```

**Example**:

```shell
sshfs [email protected]:/remote/directory /local/mountpoint
```

#### Unmount a Remote Directory

When you're done, you can unmount the remote filesystem with the `fusermount` command followed by `-u` and the local directory.

```shell
fusermount -u [local_mount_point]
```

**Example**:

```shell
fusermount -u /local/mountpoint
```

### Notes

- Ensure that the user has the necessary permissions to access the remote directory.
  
- The local mount point must exist and be an empty directory.

- `sshfs` can be used in scripts and allows for automation of file management tasks without having to copy files back and forth between local and remote systems.

### Use Cases

- **Development**: Developers can work on files locally while they are executed or served remotely.
  
- **Data Management**: Manage remote data without needing to copy it locally for minor edits or updates.

- **Remote Processing**: Work with data on a remote server without moving it, which is particularly useful for large datasets.

### Limitations

- **Network Dependency**: Your access to the files is dependent on network conditions.
  
- **Performance**: Depending on the network latency and bandwidth, working with large files or directories might be slower compared to local access.

- **Concurrency**: It’s not optimal for scenarios where multiple users need to access and edit the same files concurrently.

In summary, `sshfs` provides a convenient way to interact with remote files without needing to copy them locally, enabling you to work with them as though they were on your local machine, albeit with some potential latency depending on your network conditions.
