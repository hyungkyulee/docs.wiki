MS SQL LocalDB is not available on .net core project with Rider on MacOS. 

## install Docker Desktop on Mac
- download docker desktop from https://www.docker.com/products/docker-desktop
- install and run docker on Mac (* check if it's meet the minimum memory requirement: 2GB, 4GB recommended)

## pull the SQL Server 2019(or latest version)
(* ref: https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-ver15&pivots=cs1-bash)
- download SQL Server 2019 Linux container image from MS Container Registry
```bash
sudo docker pull mcr.microsoft.com/mssql/server:2019-latest

e.g.)
(base) ➜  ~ sudo docker pull mcr.microsoft.com/mssql/server:2019-latest
Password:
2019-latest: Pulling from mssql/server
8e128b580ca0: Downloading  11.98MB/26.71MB
069545734e12: Download complete 
5e3755f4d999: Download complete 
c1b41e6e4ba8: Download complete 
d8579de2f3a2: Downloading  7.256MB/42.55MB
9d72f33eeb8c: Downloading  10.26MB/359.7MB
547793e22b5b: Waiting
```

- check if any docker process with another image is running already
```bash
sudo docker ps -a
```
  - Stop and Remove the existing images running
  ```bash
  (base) ➜  ~ docker ps
  CONTAINER ID   IMAGE                                        COMMAND                  CREATED        STATUS        PORTS                    
  NAMES
  bf6a5864e9c4   mcr.microsoft.com/mssql/server:2017-latest   "/opt/mssql/bin/nonr…"   13 hours ago   Up 13 hours   0.0.0.0:1433->1433/tcp   
  sql1

  (base) ➜  ~ docker stop sql1
  sql1

  (base) ➜  ~ docker ps
  CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

  (base) ➜  ~ docker rm sql1
  sql1
  ```

- run the container image with Docker
```bash
sudo docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=YourStrong@Passw0rd" \
   -p 1433:1433 --name sql1 -h sql1 \
   -d mcr.microsoft.com/mssql/server:2019-latest
``

example)
```bash
(base) ➜  ~ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
(base) ➜  ~ sudo docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=hkPassw0rd" \ 
> -p 1433:1433 --name sql1 -h sql1 \
> -d mcr.microsoft.com/mssql/server:2019-latest
Password:
Sorry, try again.
Password:
3766625e0b60c16f68606a6662555128d11707f7d8581cd94ede82bc2df6e188
(base) ➜  ~ docker ps
CONTAINER ID   IMAGE                                        COMMAND                  CREATED          STATUS          PORTS                    NAMES
3766625e0b60   mcr.microsoft.com/mssql/server:2019-latest   "/opt/mssql/bin/perm…"   11 seconds ago   Up 10 seconds   0.0.0.0:1433->1433/tcp   sql1
```


