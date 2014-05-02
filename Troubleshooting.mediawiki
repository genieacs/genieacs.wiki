This article is centered around troubleshooting different problems with genieacs/genieacs-gui or the other underlying and needed programs.

'''MongoDB'''

If you, like I did, use the MongoDB from the Ubuntu repository instead of the latest version from their [https://www.mongodb.org/ website], it's possible you run into the following problem. While starting up genieacs-cwmp the following error is thrown:

<pre>
freetz@freetz-linux:~$: ./genieacs/bin/genieacs-cwmp
Failed to load c++ bson extension, using pure JS version

/home/freetz/genieacs/node_modules/mongodb/lib/mongodb/mongo_client.js:378
          throw err
                ^
TypeError: Cannot call method 'collection' of null
    at /home/freetz/genieacs/lib/db.js:22:6
    at /home/freetz/genieacs/node_modules/mongodb/lib/mongodb/mongo_client.js:375:11
    at process._tickCallback (node.js:415:13)
Failed to load c++ bson extension, using pure JS version

/home/freetz/genieacs/node_modules/mongodb/lib/mongodb/mongo_client.js:378
          throw err
                ^
TypeError: Cannot call method 'collection' of null
    at /home/freetz/genieacs/lib/db.js:22:6
    at /home/freetz/genieacs/node_modules/mongodb/lib/mongodb/mongo_client.js:375:11
    at process._tickCallback (node.js:415:13)
</pre>

Cause for this behaviour is an unclean close of MongoDB and after that MongoDB can't be started anymore. For the "repository version" of MongoDB the path for all the database is '''''/var/lib/mongodb/''''':

<pre>
freetz@freetz-linux:~$ cd /var/lib/mongodb
freetz@freetz-linux:/var/lib/mongodb$ ls -al
drwxr-xr-x  3 mongodb mongodb     4096 Mai  1 07:29 .
drwxr-xr-x 49 root    root        4096 Apr 25 17:20 ..
-rw-------  1 mongodb nogroup 67108864 Apr 25 21:01 genieacs.0
-rw-------  1 mongodb nogroup 16777216 Apr 25 19:44 genieacs.ns
-rw-------  1 mongodb nogroup 16777216 Apr 25 18:57 local.ns
-rwxr-xr-x  1 mongodb nogroup        0 Mai  1 07:29 mongod.lock
drwxr-xr-x  2 mongodb nogroup     4096 Mai  1 07:29 _tmp
</pre>

It's visible that all the files have no group allocation. To resolve this issue, set the two following commands:

<pre>
sudo chown -R mongodb:mongodb /var/lib/mongodb/
sudo -u mongodb mongod --repair --dbpath /var/lib/mongodb/
</pre>

Now, MongoDB should be available again and genieacs-cwmp should start-up normal. For further information use this external [http://askubuntu.com/questions/175406/mongodb-suddenly-stopped-working-today-12-04 link]. 