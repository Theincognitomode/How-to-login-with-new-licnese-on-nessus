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
<img width="749" height="132" alt="image" src="https://github.com/user-attachments/assets/9f710c73-fdca-4476-88a7-186b559154e7" />

5. Enable and start the nessus
```
sudo systemctl enable nessusd.service
sudo systemctl start nessusd.service
```

<img width="1231" height="94" alt="image" src="https://github.com/user-attachments/assets/42a7e497-715e-4b9a-83f7-08e05b8cf903" />

And check the status using the 'status' parameter on the same command above.
6. Then navigate to the site `https://127.0.0.1:8834`
<img width="1231" height="94" alt="image" src="https://github.com/user-attachments/assets/b5416725-b478-4e8a-9a29-8a4ecf6a9b67" />


You will be presented with screen like this, click on continue 

7. Then click on Register for Nessus Essentials,
<img width="1231" height="94" alt="image" src="https://github.com/user-attachments/assets/e447ec48-d8de-478b-8c2b-dcf3380e69d4" />


8. Then register again and you are good to go for next 5 ip scans, the only draw back of this is it takes around 15 mins again for the plugins to compile.
