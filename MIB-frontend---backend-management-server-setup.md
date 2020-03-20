```
apt update
apt install -y python
apt install -y python-pip
apt install -y python-psycopg2
apt install -y libpq-dev
apt install -y nodejs
npm install -g serve
npm install -g webpack webpack-dev-server
```

Assuming that the `backend_server` project folder is located at `/var/www`,
install backend server dependencies
```
cd /var/www/backend_server
pip install -r requirements.txt
```

### Install Postgresql
```
apt install postgresql
```
Change to Postgresql user
```
sudo su - postgres
```
Access Postgresql from user `postgres`
```
psql
```
Set password for `postgres` user inside Postgresql
```
ALTER USER postgres PASSWORD 'myPassword';
```
Create MIB database
```
CREATE DATABASE mib;
```

Start the backend server in the background of a tmux session
```
cd /var/www/backend_server

tmux 
python IssMain.py &
```

Assuming that the `frontend_server` project folder is located at `/home/user/`,
Start the frontend server in the background
```
cd /var/www
serve -s frontend_server
```