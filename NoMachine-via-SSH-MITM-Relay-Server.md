# Overview
**3 Different Computers are Involved**

1. Rented VPS 
2. Windows Computer you wish to remotely control
3. Your Computer you wish to control the Windows Computer From

# Setup

### Rented VPS
1. [https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04)

2. Create a new user for the Windows Computer
3. Create another new user for Your Computer
4. Generate and Install ssh keys on each devices associated user
5. `sudo pkill -U username` will force the clients autossh deamon to reset

### Windows Computer
1. Install cygwin [https://www.cygwin.com/install.html](https://www.cygwin.com/install.html)
2. From: [https://gist.github.com/roxlu/5038729](https://gist.github.com/roxlu/5038729)


### Your Computer