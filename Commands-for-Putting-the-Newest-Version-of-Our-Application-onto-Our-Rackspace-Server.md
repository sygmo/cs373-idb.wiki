# Running Star Lords on Rackspace		
Our application runs on the Rackspace server with IP: http://104.130.244.239		

We SSH onto our server using: 
`ssh -i .ssh/id_rsaRack root@104.130.244.239`		

# Refreshing the Version of Our Application on Rackspace
Once we’re logged in, we can pull the newest files from GitHub onto our server using git pull.
		
We can activate the virtual environment with source /my-venv/bin/activate or `. bin/activate`.	
Go to the cs373-idb file. The site is being deployed through python in a persistent window using GNU screen by the GNU project. The persistent window can be accessed through the command **screen -r** where the site can be deployed. to get out of the persistent screen the **Ctrl+a+d** shortcut can be used.		
The site can then be navigated with http://104.130.244.239. 		