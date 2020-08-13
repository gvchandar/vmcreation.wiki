* * * •	Enable VT-X flag in BIOS setup
* * * •	Disable Hyper-V in  add program/features setup
* * * •	Install Oracle Virtual Box
* * * •	Install Vagrant
* * * •	Create a vagrant file vagrant init
* * * •	Update vagrantfile with valid value
* * * •	Get SSH details
* * * o	vagrant ssh-config  
* * * o	Get SSH private key in PEM format 
* * * o	Convert the key to PPK format using puttyKeyGen
* * * •	Login to the server using user vagrant and newly generated key
* * * •	In the new system,
* * * o	yum install -y tree net-tools docker git
* * * o	yum install -y gcc kernel-devel make
