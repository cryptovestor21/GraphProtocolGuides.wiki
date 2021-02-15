# Summary
This guide provides instructions for:
* Installing all Graph components - graph-node, indexer-agent, graph-cli, indexer-cli, indexer-service
* Where relevant, configuring a systemd unitfile for each component, so they auto-restart on failure.

## Acknowledgements and Disclaimer
The contents of this guide has been pulled together from a variety of sources. It has been tested on Ubuntu Server 18.04 and 20.04. Your mileage may vary. The exact versions of Graph components needed for mainnet/testnet are documented [here](https://github.com/graphprotocol/indexer/blob/main/docs/networks.md#testnet-httpstestnetthegraphcom-rinkeby) - many of the commands include specific versions of the Graph software and you will need to crosscheck and use the latest versions approved for the network you are deploying on. 

## Prerequisites
First and foremost, it is assumed that you have [decided on your architecture](https://github.com/cryptovestor21/GraphProtocolGuides/wiki/Decide-on-your-Architecture) before starting this guide - VMs or containers, storage sizing and redundancy, Eth node choice. At all times, this guide will use the [reference architecture](https://github.com/cryptovestor21/GraphProtocolGuides/wiki/Decide-on-your-Architecture#reference-architecture) for all instructions. This guide is not intended for absolute beginners. It assumes some knowledge of using a linux terminal. Before you get started you will need to have your Ubuntu server instance up and running and up to date. Your server will require an internet connection. This guide assumes that you are logged into the server using a non-root account with SUDO access. Security will not be covered in this guide.

## graph-node installation

Additional packages that may need to be installed: 

Rust - `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
Rust - `sudo apt-get install libssl-dev`
Rust - `sudo apt-get install pkg-config` 

Git - `sudo apt install git`

Build-essential - `sudo apt install build-essential` (required for compiling graph-node)

Make a directory graph-node in home:
`mkdir ~/graph-node`

#### Build graph-node
Download and compile the tagged release of graph-node using the following command:

`cd ~/ && rm -rf ~/graph-node && git clone https://github.com/graphprotocol/graph-node ~/graph-node && cd ~/graph-node && git checkout v0.21.1 && cargo build --release`

In the above case we are downloading the `v0.21.1` tag. Make sure and check that you are using the right version for the network you are deploying to as per the link in the Acknowledgements section.

#### Configure graph-node startup script
Run the following to create the graph-node startup script

```
tee ~/graph-startup.sh<<EOF

#!/bin/bash
source $HOME/.cargo/env
cd $HOME/graph-node

cargo run -p graph-node --release -- \
        --node-id graph-test-node-0 \
        --postgres-url postgresql://postgres:changeme@graph-test-postgres-0:5432/graph-node \
        --ethereum-rpc mainnet:http://graph-test-eth-0:8545 \
        --ipfs https://ipfs.testnet.thegraph.com

EOF
```
Make the script executable by running `chmod +x graph-startup.sh`

As a preliminary test, you can manually execute the script `./graph-startup.sh` and should see the initial compilation process kick off (this will take some time)
```
$ ./graph-startup.sh 
   Compiling libc v0.2.80
   Compiling proc-macro2 v1.0.24
   Compiling syn v1.0.48
   Compiling log v0.4.11
   Compiling lazy_static v1.4.0
     Building [============>            ] 10/650...
```



### graph-node systemd configuration

```
sudo tee /etc/systemd/system/graphindexer.service<<EOF

[Unit]
Description=Graph Indexer Node
After=network.target 
Wants=network.target
[Service]
User=node
Group=node
WorkingDirectory=/home/node/
StandardOutput=journal
StandardError=journal
Type=simple
Restart=always
RestartSec=5
ExecStart= /home/node/graph-startup.sh

[Install]
WantedBy=default.target
EOF
```

Reload the systemd daemon to include the new service configuration

```
sudo systemctl daemon-reload
```

Start the graph-node service

```
sudo systemctl start graphindexer.service
```

Check that graph-node is running as expected

```
sudo systemctl status graphindexer.service
```

