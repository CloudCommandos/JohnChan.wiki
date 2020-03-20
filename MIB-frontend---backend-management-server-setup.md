```
apt update
apt install -y python
apt install -y python-pip
apt install -y python-psycopg2
apt install -y libpq-dev
apt install -y nodejs
snap install serve
```

Assuming that the `backend_server` project folder is located at `/home/user/`,
install backend server dependencies
```
cd /home/user/backend_server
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
cd /home/user/backend_server

tmux 
python IssMain.py &
```

Assuming that the `frontend_server` project folder is located at `/home/user/`,
Start the frontend server in the background
```
cd /home/user
serve -s frontend_server
```