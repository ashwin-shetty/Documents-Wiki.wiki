### Ansible Synchronize
```java
d: indicates change in destination file
f: indicates a file
t: indicates change in timestamps
s: indicates change in size

for reference
        ".d..t...... /java/",
        ".d..t...... resource/",
        ".d..t...... test/",
        "<f.st...... int/docker-compose.yml",
        ".d..t...... others/"
```

### Ansible Test 
```java
 ansible all -m ping -i ansible_hosts -u ashu-user

```
### Run a command in all remote machine
```java
  ansible all -i ansible_hosts -u trafuser -a "df -h"
```