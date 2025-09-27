[Zammad](https://zammad.org/) is a web-based, open source user support/ticketing solution.
<br>

## Installation on Docker
<br>

##Prerequisites
* This documentation expects you already have a working Docker Compose environment.
* Make sure to have at least 4 GB of RAM to run the containers.
* Adjust your host’s settings to run Elasticsearch properly:
```
sysctl -w vm.max_map_count=262144
```
<br>


First, make sure that [git](https://git-scm.com/) is installed on our system as we will be cloning it's github repo. Once installed, we will then need to clone it.

```
git clone https://github.com/zammad/zammad-docker-compose.git
```
<br>

Navigate to the ```zammad-docker-compose``` directory.

```
cd zammad-docker-compose
```
<br>

Let's start the application now.

```
docker compose up -d
```
<br>

We can then access it now via ```http://localhost:8080```.



