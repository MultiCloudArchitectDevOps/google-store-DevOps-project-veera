
### Backend Deployment
- clone the repo
- sitch to backend
- install the dependyncies
  ```
  sudo yum update -y
  sudo  yum install python3-pip -y
  sudo dnf install mariadb105-server -y
  ```
## Initilize the rds databse
```
mysql -h <rds-endpoint> -u admin -p<password> < test.sql   # change your detiils
mysql -h microservices.cuk1or8kdbv9.us-east-1.rds.amazonaws.com -u admin -pCloud123 < test.sql    # this  example commnd chnage values according to  your  end
```
- change the rds details inn .env
- create the environnmnet in server for python applicationn deploymnet
```
python3 -m venv venv
source venv/bin/activate
```
- Install requriments.txt
```
pip install -r requirements.txt
```

- chanage rds and mail vales .env file  

# Run the  python backend application
```
nohup python3 app.py > app.log 2>&1 &
```
### Frontend Deployment

- clone the repo
- sitch to frontend
- install the dependyncies

```
sudo yum update -y
sudo  yum install nginx -y
sudo systemctl start nginx
sudo systemctl enable  nginx
```
- change the backend  priavte ip or loadbalncer url on ```frontend/main``` nginx.conf and copy to nginx proxy path
```
 sudo cp -r frontend/main/nginx.conf  /etc/nginx/conf.d/default.conf

```
- after this copy the   files to nginx path
- run this command this command form frontend path 
```
sudo cp -r * /usr/share/nginx/html/
sudo cp -r main/*    /usr/share/nginx/html/
```
- restart the nginx and verify proxy

```
sudo nginx -t
sudo systemctl reload nginx
```

- hit frontend public ip
```
