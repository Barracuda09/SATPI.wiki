- To setup an multicast stream via HTTP request use the parameter:
  - multicast=IP_ADDR,RTP_PORT,RTCP_PORT,TTL
wget -qO- "http://192.168.0.110:8875/?multicast=234.0.1.1,10002,11002,1&freq=11954&sr=29900&msys=dvbs2&mtype=8psk&pol=h&fec=23&pids=0,1,16,17,18,3600,3601,3611,3661"