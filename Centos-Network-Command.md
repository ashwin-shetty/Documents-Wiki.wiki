****Centos Network Command****

#### 1. Get Root Access : 
```sh 
 sudo su
```

#### 2. Get IP Address : 
```sh 
 hostname -I 
```

#### 3. Restart Server : 
```sh 
systemctl reboot
```

#### 4. Get Timezone : 
```sh 
ls -l /etc/localtime
```

#### 5. Get Mac Addres : 
```sh 
ip a | grep fe60
# grep if you have some idea of mac address
```
