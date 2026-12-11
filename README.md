
# Multi-Site Hub-and-Spoke WireGuard VPN

Name: Taiwo Ajose
Date: December 10, 2026

## Overview

This lab connects two branch offices to a central HQ gateway using WireGuard and Containerlab. Both branches can access the HQ server and communicate with each other through the VPN.

## Setup

Load WireGuard and create the keys directory:

```bash
sudo modprobe wireguard
mkdir -p keys
```

Generate the WireGuard keys:

```bash
docker run --rm -v "$PWD/keys:/keys" alpine:latest sh -c '
apk add --no-cache wireguard-tools &&
umask 077 &&
for node in hq-gw branch-east branch-west; do
    if [ ! -s "/keys/$node.key" ]; then
        wg genkey > "/keys/$node.key"
    fi
    wg pubkey < "/keys/$node.key" > "/keys/$node.pub"
done
'
```

Deploy and inspect the lab:

```bash
sudo containerlab deploy -t lab.clab.yml --reconfigure
sudo containerlab inspect -t lab.clab.yml
```

All seven containers were successfully deployed. 
