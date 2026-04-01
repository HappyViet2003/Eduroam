# Tutorial for connecting to Easyroam at a university on a Linux device

1. Visit `https://www.easyroam.de` and create a `.p12` File for a Linux profile

2. Put the file in the same directory as the `easyroam_extract.sh` and `easyroam_nmcli.sh`.

3. Execute in the CLI Terminal:
```sh
sudo bash easyroam_extract.sh [Name].p12
```

4. Execute in the CLI Terminal: 
```sh
sudo bash easyroam_nmcli.sh
```

5. (Optional) For evidence that everything worked u can execute in the CLI Terminal:
```sh
sudo openssl x509 -enddate -noout -in /etc/easyroam-certs/easyroam_client_cert.pem
```