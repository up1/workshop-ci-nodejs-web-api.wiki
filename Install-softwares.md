## [SonarQube](https://hub.docker.com/_/sonarqube)
```
$sysctl -w vm.max_map_count=524288
$sysctl -w fs.file-max=131072
$ulimit -n 131072
$ulimit -u 8192
```

Create container
```
$docker container run -d --name sonarqube -p 9000:9000 sonarqube:25.6.0.109173-community
$docker container logs sonarqube --follow 
```

## [NGINX on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04)
```
$sudo apt update
$sudo apt install nginx
$sudo ufw app list
$sudo ufw allow 'Nginx HTTP'
$sudo ufw status
```

```
$sudo systemctl stop nginx
$sudo systemctl status nginx
$sudo systemctl restart nginx
$sudo systemctl reload nginx
```

Deploy file to `/var/www/html/`