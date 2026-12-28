# Nginx SSL

```
openssl req -in test.csr -noout -text | grep "Subject:"
openssl x509 -in test.crt -text -noout

netstat -tpln
nginx -t

```



1. /etc/nginx/conf.d/default.conf

```
upstream php-pimcore10 {
server unix:/var/run/php-fpm/php-fpm.sock;
}

server {

listen 443 ssl;
server_name 192.168.0.10 ;

# SSL Configuration
ssl_certificate     /etc/webserver/ssl/test.crt;
ssl_certificate_key /etc/webserver/ssl/test.key;

# SSL Protocol Settings
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
ssl_prefer_server_ciphers on;

# SSL Session Parameters
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_session_tickets off;

#listen 80;
#server_name 127.0.0.1;

root /var/www/html/public;
index index.php;

# Filesize depending on your data
client_max_body_size 100m;

# It is recommended to seclude logs per virtual host
access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log error;

# Filesize depending on your data
client_max_body_size 100m;

# It is recommended to seclude logs per virtual host
access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log error;
```

<pre><code><strong>curl https://192.168.0.10 -vvvv --insecure  -L -H
</strong>curl --cacert /etc/webserver/ssl/test.crt https://192.168.0.10 -vvvv

cd /etc/pki/ca-trust/source/anchors/
sudo cp -rf /etc/webserver/ssl/test.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust extract

systemctl restart nginx
systemctl restart php-fpm
</code></pre>

```
iptables -L -n 
sudo firewall-cmd --list-port
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-port
```

