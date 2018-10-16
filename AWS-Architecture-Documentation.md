Documentation on AWS Usage

 t2.medium linux 2 ami

Instructions to run nano monitoring

sudo yum install git

sudo yum install -y docker

sudo service docker start

sudo usermod -a -G docker ec2-user

_logout then log back into for permissions to change_

sudo curl -L https://github.com/docker/compose/releases/download/1.20.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

sudo amazon-linux-extras install epel

sudo yum install p7zip p7zip-plugins 

git clone https://github.com/lephleg/nano-node-docker.git

cd nano-nano-docker

sh ./setup.sh -sf

curl -d '{ "action" : "wallet_create" }' 127.0.0.1:7076

curl -d '{ "action": "account_create", "wallet": "XXXXXX" }' 127.0.0.1:7076. //XXXXX place the outup of wallet-create

Edit the nano-node-monitor/config.php and uncomment nanoNodeAccount, nanoNodeRPC, nanoNodeRPCPort, 

Link to install virtualenv
___________________________________________Moving on to other implementation _____________________________

Edited the setup script: To be posted, Then od these instructions

sudo chmod +x 400 && ./setup
curl -d '{"action" :"stop" }' http://localhost:7076
vim /etc/fstab ( insert line  "tmpfs /media/ramdisk tmpfs nodev,nosuid,size=3000M 0 0"  )
mkdir /media/ramdisk && mount -a
curl -d '{"action" :"stop" }' http://localhost:7076
cp -a ~/RaiBlocks /media/ramdisk
cd ~/rai-14.2.0-Linux/bin
./rai_node --daemon --data_path=/media/ramdisk