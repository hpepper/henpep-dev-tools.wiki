# VoIP

[](https://github.blog/2022-02-14-include-diagrams-markdown-files-mermaid/)

```mermaid
flowchart TD
  A[Deploy] --> B{Is it friday?};
  B -- Yes --> C[Do not deploy!];
```

```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```

```stl
solid cube_corner
  facet normal 0.0 -1.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 1.0 0.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
  ...
```

## SIP

* [](https://opensips.org/)

## WebRTC

* [](https://webrtcforthecurious.com/)
* [](https://github.com/webrtc/samples/tree/gh-pages/src/content/peerconnection/trickle-ice)

## TURN

* coturn
  * [](https://github.com/coturn/coturn)
  * [](https://github.com/coturn/coturn/tree/master/docker/coturn)
  * [](https://github.com/coturn/coturn/blob/master/README.turnserver)
  * [](https://github.com/coturn/coturn/blob/master/README.turnadmin)
  * [](https://ourcodeworld.com/articles/read/1175/how-to-create-and-configure-your-own-stun-turn-server-with-coturn-in-ubuntu-18-04)
  * [](https://docs.microsoft.com/en-us/gaming/azure/reference-architectures/stun-turn-server-in-azure)
  * [Testing](https://ourcodeworld.com/articles/read/1526/how-to-test-online-whether-a-stun-turn-server-is-working-properly-or-not)
  * [utils](https://github.com/coturn/coturn/blob/master/README.turnutils)
* [](https://bloggeek.me/webrtc-turn/)

In order to get the coturn 'relay' to work I had to define and use the 
/etc/turnserver.conf

* lt-cred-mech
* user=guest:secret

* run_coturn.sh 

```bash
#!/usr/bin/bash

/usr/bin/turnserver -c /etc/turnserver.conf --pidfile /run/turnserver/turnserver.pid --log-file=stdout --listening-ip=10.5.0.4 --verbose

# --external-ip=  I think I needs this as well, when running in Azure, but not sure. the Tickle ICE shows the internal 10.5.0.4 IP in relay, and I'm thinking it should probably be the public IP instead shown.
```

Installstion (from memory)

1. sudo apt install coturn
2. sudo systemctl stop coturn
3. sudo systemctl disable coturn

## Scratch pad

* [](https://dwaves.de/2019/10/14/open-source-voip-for-gnu-linux-voiceoverip-softphones-via-sipgate-twinkle-twinkle-little-star/)
