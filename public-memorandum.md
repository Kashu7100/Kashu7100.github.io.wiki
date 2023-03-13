## Dev
### local and server development
VS Code development addons:
1. develop directly on a server ([Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh)): no backup
2. develop on a local machine and share with the server (SFTP): automatically syncs on saving (can take a backup)

### debugging 
* use `import pdb; pdb.set_trace()`
* disable CUDA (make sure the code runs on CPU)