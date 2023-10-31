Since livesim2 comes with some small piece of test content, it is very easy to set up your own server.

## Using stackscript
One particular example is the following Linode stack script by Peter Chave who sets up a livesim2 service:

https://cloud.linode.com/stackscripts/1189972

*Note, the required Go version is now 1.21 (has been changed below)!*

```sh
#!/bin/bash

  
# Install build tools
apt update
apt install -y build-essential
  
# Install GO
cd /root
wget https://go.dev/dl/go1.21-3.linux-amd64.tar.gz
rm -rf /usr/local/go && tar -C /usr/local -xzf go1.21.3.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
  
# Clone livesim2 repo
git clone https://github.com/Dash-Industry-Forum/livesim2
  
# Build livesim2 app
cd livesim2
go mod tidy
make build
  
# Create systemd service
cat > /etc/systemd/system/livesim2.service << "EOF"
[Unit]
Description=Livesim2 Service
Wants=network-online.target
After=network-online.target
  
[Service]
Restart=always
RestartSec=30s
ExecStart=/root/livesim2/out/livesim2 --vodroot=/root/livesim2/cmd/livesim2/app/testdata/assets
  
[Install]
WantedBy=multi-user.target
EOF
  
# Start livesim2 at boot and now...
systemctl enable livesim2
systemctl start livesim2
```

One could also add more content by downloading content to an appropriate folder before the service is started and change the `--vodroot` parameter to point to that folder.

## Manually with livesim-content

```sh
apt update
apt install -y build-essential

snap install --classic go

# Clone livesim2 repo
git clone https://github.com/Dash-Industry-Forum/livesim2
  
# Build livesim2 app
cd livesim2
go mod tidy
make build

# Download livesim-content and unpack it

cd ../
git clone https://github.com/Dash-Industry-Forum/livesim-content
cd livesim-content
./unpack_all.sh

# Start livesim2 server (interactive) with HTTPS to your domain via Let's Encrypt
cd ../livesim2
./out/livesim2 --vodroot ../livesim-content --domains=my.domain.org
```

To make a service, create a systemd service as above. Some useful options are:
`--maxrequests=1000 --logformat=json`
where the first one limits the number of requests for every IP address per 24h.


