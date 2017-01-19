## vSphere/vCenter is so SLOW! / I can't Login!
 - The flash version of vcenter is known to be slow and laggy, if you can, try the new html5 client.
 - If you still have problems, clear your browser cache and other browsing data. 
    - Visit this page and view the appropriate instructions for your platform to do this:
    - http://www.coloradomesa.edu/information-technology/services/how-to.html#collapse11
    - (expand "Clear Browser Cache")


## How do I create a VM? 
 - We will soon have a full write up on this. When you are in the vCenter view, look to the left navigation pane and select the second tab to take you to the VM folder view. Expand the tree until you see the students folder, and expand further to find the folder with your username on it.
 - Right click your user folder and go to "New" and there should be an option to create a VM. There are many options to flip through, but it should be able to walk you through creating a new VM. 
 - You will also have to select a compute resource, and you will need to expand the tree to find the users/<your username> resource pool. Select this and you will be able to continue.

## How many GB of ram can i use? CPU?
 - When you use your user resource pool, by default we have it set to a max of 8GB across all VM's in that resource pool.
 - CPU usage is split up in to shares measured by "GHz" or "MHz". It's really just a proportion of available CPU time on the servers, and we have it set to a maximum of 5Ghz out of our current total of 38Ghz. 
 - If you require more CPU time or RAM, contact a lab assistant to increase your quota.
 - **Note:** We may refuse resource increases later in a semester if too many resources are already being used. You can consult the graphs page at https://graphs.crl.coloradomesa.edu/dashboard/db/vmware-flambx-new to see if we are at (or close to) capacity. (this graphs web page also flashes by on the CSTV in front of WS118 and WS120)


