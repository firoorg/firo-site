---
layout: guide
title: "Using Firo with Tor"
summary: 
tags: [guide]
author: "Anwar P."
permalink: /guide/firo-with-tor.html
---

**This guide is a work in progress.**

***WARNING: Different users require different levels of security from Tor. Please ensure that your settings matches your risk level.***

***Note: If you are using external/standalone Tor, please modify this guide accordingly.***

## Firo Setup

Firo comes bundled with its own built-in Tor. It can be turned on easily by checking the `"Anonymous communication with Tor"` box in Firo Core or by adding `torsetup=1` to `firo.conf` if you're using firod.

This routes outbound connections through Tor. Firo also starts a Tor hidden service on port 8168, so your node can accept inbound connections through its own .onion address. You can find this address in the `tor/onion/hostname` file under [Firo's data directory](https://github.com/firoorg/firo/wiki/Default-data-directories).

**Note:** By default your node will still also listen on your regular IP address, so it can be visible there.

This built-in address is not listed in `getnetworkinfo`. If you also want Firo to register an onion address through Tor's control port and list it there, add the following to your `firo.conf` and complete the additional setup below:

```
torsetup=1

listen=1
listenonion=1

proxy=127.0.0.1:9050
onion=127.0.0.1:9050
torcontrol=127.0.0.1:9051
```

## Additional Tor setup

To use built-in Tor with .onion address, you will need to create a `torrc` file in the `tor` subdirectory under [Firo's data directory](https://github.com/firoorg/firo/wiki/Default-data-directories) with the following contents:

```
SocksPort 127.0.0.1:9050
ControlPort 127.0.0.1:9051
CookieAuthentication 0
Log notice stdout
```

If successful, you can check for .onion address when running the `getnetworkinfo` RPC command.

If you want to connect to and only to Onion peers, please add `onlynet=onion` to `firo.conf`. Please note that you might need to manually add peers in this mode.
