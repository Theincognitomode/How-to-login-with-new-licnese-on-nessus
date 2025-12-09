## How to install again from scratch

1. Stop the Nessus service
```
sudo systemctl stop nessusd.service
sudo systemctl disable nessusd.service
sudo pkill nessusd
```

2. Remove the Existing Nessus Installation
```
sudo rm -rf /opt/nessus/
sudo rm -rf /etc/systemd/system/nessusd.service
sudo rm -rf /etc/init.d/nessusd
```

3. Download the Latest Nessus Installer (Download the Latest Nessus Installer)
4. Install the Nessus, navigate to the folder where you have downloaded it and run the following command:
```
sudo dpkg -i <package_name>
```
![[Pasted image 20251210025308.png]]
5. Enable and start the nessus
```
sudo systemctl enable nessusd.service
sudo systemctl start nessusd.service
```

![[Pasted image 20251210025327.png]]

6. Then navigate to the site `https://127.0.0.1:8834`
![[Pasted image 20251210025427.png]]

You will be presented with screen like this, click on continue 

7. Then click on Register for Nessus Essentials,
![[Pasted image 20251210025528.png]]

8. Then register again and you are good to go for next 5 ip scans.