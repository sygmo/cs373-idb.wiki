Our application runs on the Rackspace server with IP: http://104.130.244.239
We SSH onto our server using: ssh -i .ssh/id_rsaRack root@104.130.244.239
Once we’re logged in, we can pull the newest files from GitHub onto our server using git pull.
We can activate the virtual environment with source /my-venv/bin/activate. 
Go to the cs373-idb file.  Then, from within that file we can call these following commands for nginx and uwsgi:
sudo /etc/init.d/nginx stop
sudo /etc/init.d/nginx start
uwsgi --ini universe_uwsgi.ini
The site can then be navigated with http://104.130.244.239.