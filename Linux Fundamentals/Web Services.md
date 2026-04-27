sudo apt install apache2 -y
sudo systemctl start apache2
apachectl -k restart
curl -I http://localhost:8080

curl i wget


http-server -p 8080  
php -S 127.0.0.1:8080  
