Uses Certbot to generate the certificate.

1. (run in WSL) `certbot certonly --manual --preferred-challenges=dns -d music.pendevx.com`

After running this command, create a TXT record in the hosted zone with the value certbot requires. Wait for propogation to complete then continue

2. (run in WSL) `cp -r /etc/letsencrypt/live/music.pendevx.com/ /mnt/c`

Copies the certificate and key to `C:\music.pendevx.com\`

3. Copy the certificates to the s3 bucket `doublesharp-other-artifacts`, under the folder `ssl_certs/`. This enables the api gateway to retrieve the certificate and key from s3 via user data on startup.