# 🚀 Pre-requisites🚀

* **Hardware**: [Cat6 Ethernet Cable](https://www.amazon.com/Ethernet-Cable-Meters-Network-Internet/dp/B00GBBSP6S/ref=sr_1_5?dchild=1&keywords=6%22+ethernet+cable&qid=1629051474&sr=8-5)
  * _Note: Connect Raspberry Pi to the router with Cat6 cable_
* **OS Image**: [Ubuntu Server 20.04.2 LTS](https://wiki.ubuntu.com/FocalFossa/ReleaseNotes)
  * _Note: Raspberry Pi Imager v1.4 will display 2 options: `32-bit` & `64-bit`, choose the 64-bit server OS)_
* **Raspberry Pi Model**: [4B (4GB) or higher](https://www.amazon.com/Raspberry-Model-2019-Quad-Bluetooth/dp/B07TC2BK1X/ref=sr_1_3?dchild=1&keywords=Raspberry+Pi+4B&qid=1629051651&sr=8-3) 
* **Recommended Imager:** [Official Raspberry Pi Imager](https://www.raspberrypi.org/software/)  

_Note: Must have all ready used Raspberry Pi Imager, or other tool, to flash install Ubuntu 20.04 LTS image onto an SD card_

## Deploying this project to a Raspberry Pi
1. Find your Raspberry Pi address (using MacOS) 
```shell
ping ubuntu
```
**Example output:** 
```console
PING ubuntu (192.168.50.178): 56 data bytes
64 bytes from 192.168.50.178: icmp_seq=0 ttl=64 time=15.657 ms
64 bytes from 192.168.50.178: icmp_seq=1 ttl=64 time=20.904 ms
64 bytes from 192.168.50.178: icmp_seq=2 ttl=64 time=10.345 ms
64 bytes from 192.168.50.178: icmp_seq=3 ttl=64 time=2.780 ms
64 bytes from 192.168.50.178: icmp_seq=4 ttl=64 time=12.315 ms
```
2. SSH into your Raspberry Pi using the address found from our `ping` command
```
ssh ubuntu@192.168.50.178  
```
**Example output:**
```console
$ ssh ubuntu@192.168.50.178
 ubuntu@192.168.50.178's password: 
 Welcome to Ubuntu 20.04.2 LTS (GNU/Linux 5.4.0-1028-raspi aarch64)

  * Documentation:  https://help.ubuntu.com
  * Management:     https://landscape.canonical.com
  * Support:        https://ubuntu.com/advantage

   System information as of Sun Aug 15 18:07:09 UTC 2021

   System load:                      0.14
   Usage of /:                       2.6% of 117.13GB
   Memory usage:                     15%
   Swap usage:                       0%
   Temperature:                      39.9 C
   Processes:                        159
   Users logged in:                  0
   IPv4 address for br-5652e6823151: 172.18.0.1
   IPv4 address for docker0:         172.17.0.1
   IPv4 address for eth0:            192.168.50.178

  * Super-optimized for small spaces - read how we shrank the memory
    footprint of MicroK8s to make it the smallest full K8s around.

    https://ubuntu.com/blog/microk8s-memory-optimisation

 85 updates can be installed immediately.
 1 of these updates is a security update.
 To see these additional updates run: apt list --upgradable


 *** System restart required ***
 Last login: Sun Aug 15 15:49:51 2021 from 192.168.50.176
```

3. Clone Source
```shell
git clone https://github.com/ScooterHelmet/discord-bot-boilerplate.git
cd discord-bot-boilerplate/
```

4. Install [docker](https://docs.docker.com/engine/install/ubuntu/) and [nvm](https://github.com/nvm-sh/nvm) 
```shell
chmod u+x scripts/ubuntu-*      
./scripts/ubuntu-docker_install.sh
./scripts/ubuntu-nvm_install.sh
```

