## [SonarQube](https://hub.docker.com/_/sonarqube)
```
$sysctl -w vm.max_map_count=524288
$sysctl -w fs.file-max=131072
$ulimit -n 131072
$ulimit -u 8192
```

Create container
```
$docker container run -d --name sonarqube -p 9000:9000 sonarqube:10.0.0-developer
$docker container logs sonarqube --follow 
```