Made very quickly - errors likely

please help edit

guruvan, [Dec 24, 2017, 7:13:59 AM]:
...git clone https://github.com/mazanetwork/mazanode

to your local machine, cd into that directory

there's several directories 

mazad/.maza/maza.conf will need rpcuser and rpcpassword set
directories with a .env-template need to have that copied to .env and filled in (with the rpcuser and rpcpassword values

you should be able to start with 
 ```
 docker run -it --rm -v /usr/local/bin:/target jpetazzo/nsenter
 docker-compose up -d ipfs
 docker-enter mazanode_ipfs_1
 ```
(now you're inside the ipfs container)
 ```
 ipfs pin add -r --progress QmWsmEE9PL9rTiJtdayp8cfQoMcMqhgwxZodqtPa6A5NM9
 ipfs get -o /data/tarballs QmWsmEE9PL9rTiJtdayp8cfQoMcMqhgwxZodqtPa6A5NM9
 exit
 ```
 ```
 docker-compose up -d mazad
 ```
will start the maza daemon - it'll be a bit for it to sync the chain

when the ipfs get has finished, you can untar that
 ```
 tar -xpjvf tarballs/the_latest_mongodb_tarball
 ```
then it's set to start mongodb
 ```
 docker-compose up -d mongodb
 docker-compose logs -f mongodb 
 ```
when mongo is started, we can test the explorer
 ```
 docker-compose up-d iquidus
 ```
later we'll be able to use ipfs to get the data for tateserver (electruMAZA), and start that server

once a host/domainname is known (and published to DNS) we can run letsencrypt (not yet documented by me) to get a cert for it, and start the webserver

webserver needs config - the names of the nginx/sites-enabled/*.conf and names inside need to be changed to match the hostname selected