# Manual Install (Compacted)
## Clone repository
```shell
git clone https://gitlab.com/kennbroorg/iKy.git
```

## Install Backend
### Redis
You must install Redis
```shell
wget http://download.redis.io/redis-stable.tar.gz
tar xvzf redis-stable.tar.gz
cd redis-stable
make
sudo make install
```
And turn on the server in a terminal
```shell
redis-server
```

### Python stuff and Celery
You must install the libraries inside requirements.txt
```shell
python3.7 -m pip install -r requirements.txt
```
And turn on Celery in another terminal, within the directory **backend**
```shell
cd backend
./celery.sh
```
Finally, again, in another terminal turn on backend app from directory **backend** 
```shell
python3.7 app.py
```

## Install Frontend
### Node
First of all, install [nodejs](https://nodejs.org/en/).

### Dependencias
Inside the directory **frontend** install the dependencies
```shell
cd frontend
npm install
```

### Turn on Frontend Server
Finally, to run frontend server, execute:
```shell
npm start
```

## Browser
Open the browser in this [url](http://127.0.0.1:4200) 