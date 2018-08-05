Welcome to the proxmark3 wiki!
Proxmark3 Windows 10 the easy way WSL using ubuntu

Install ubuntu on windows 10 WSL Follow this guide
https://docs.microsoft.com/en-us/windows/wsl/install-win10

2. Open the ubuntu Terminal

Follow the Setup and build for UBUNTU 
https://github.com/iceman1001/proxmark3

3. From device manager find the com port number so if your com is com6 is ubuntu it will be /dev/ttyS6

Run  “chmod 666 /dev/ttyS6”
Edit the script proxmark3.sh with an editor and change it to the your com port 

And run bash promark3.sh


4. If you have any issues and it can not connect make this additional step
apt install screen
screen
Ctr+A c (to open a new terminal)
sudo cu -l /dev/ttyS6

Ctr+A n (to take you to the other terminal)
bash promark3.sh

Ctr+A n (to take you to the other terminal where we establish the serial connection)
Ctr+a k -> y (to kill the other terminal)



