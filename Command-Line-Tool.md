## Serve local port as hidden service
If you already have a server running on a port and want to turn it into a temporary hidden service, run this command:
```
python -m shh -p YOUR_PORT
```
The console will give you your .onion link once the service is up.

## Serve a directory as a Tor hidden service

#### Without a key file
The quickest way to serve a directory through a hidden service is to run it ephemerally without a key file:
```
cd /Some/Directory/To/Serve
python -m shh -s
```
An .onion link will be provided in the console.
#### With a key file

*Warning: Don't place your key file within the directory you're serving!*

If you want to persist an .onion address you'll need to supply a key file. Note that if the key file you supply in the command line doesn't exist it will be created (with a newly generated key).
```
cd /Some/Directory/To/Serve
python -m shh -s --key=/Path/To/Keyfile
```
