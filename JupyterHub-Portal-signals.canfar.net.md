## Access the Jupyter terminal

click on `File/New/Terminal`

## Download a file on your virtual machine

You can download a file from a computer with a ssh server with the following command 

hint: type it in the Jupyter terminal ;)

### classic command

```bash
rsync login@ip:/path/to/file . --progress
```

### if the ssh port must be set or other ssh options must be passed when you login

```bash
rsync -e 'ssh -p 443' login@ip:/path/to/file . --progress
```