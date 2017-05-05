# PDS

Little PDS wrapper (not really a PDS Object at all, just a higher interface).

Useful to pass arguments for Request method 

```js
{ args: new PDS(void 0,void 0) }
```

## API

#### parse(stdout: String) -> Map

take a stdout string and try to parse the whole str to a valid ES6 Map. Then the Map is returned.

Take this stdout (some name or version has been updated for privacy reason) : 
```
May  5 09:44:40:645 pu: SSL - init: mode=0, cipher=DEFAULT, context=OK
May  5 09:44:40:645 pu: nimCharsetSet() - charset=
======================================================
Address: hub                         Request: get_info
======================================================
hubname         PDS_PCH          12 PRIMARY
domain          PDS_PCH          12 DOMAIN
version         PDS_PCH          50 7.80
hubaddr         PDS_PCH          42 /DOMAIN/PRIMARY/primary-srv/hub
hubip           PDS_PCH          12 10.19.21.14
log_level       PDS_I             2 3
log_file        PDS_PCH           8 hub.log
license         PDS_I             2 1
expire          PDS_I            11 1546210800
ispool          PDS_PCH           4 yes
tunnel          PDS_PCH           4 yes
ssl_mode        PDS_I             2 0
ssl_cipher      PDS_PCH           8 DEFAULT
origin          PDS_PCH           5 BP2I
ldap            PDS_PCH           4 yes
ldap_version    PDS_PCH           5 1.22
requests        PDS_I             9 10255904
post_received   PDS_I            10 410915341
post_sent       PDS_I            10 450687304
post_dropped    PDS_I             2 0
sec_login_ok    PDS_I             7 964306
sec_login_failed PDS_I             3 57
sec_verify_ok   PDS_I             8 1139311
sec_verify_failed PDS_I             5 2284
sec_on          PDS_I             2 2
sec_ver         PDS_I             5 3090
uptime          PDS_I             7 917786
started         PDS_I            11 1493052494
lastrestart     PDS_I             2 0
nrestarts       PDS_I             2 0
nns_records     PDS_I             3 75
r_nns_records   PDS_I             4 133
iNameThreads    PDS_I             2 0
sessions        PDS_PPDS        607 
 0               PDS_PDS         143 
  address         PDS_PCH          18 10.19.21.14/57143
  type            PDS_PCH           4 TCP
  idle            PDS_I             2 0
  established     PDS_PCH          21 09:44:40 05 mai 2017
  lastrequest     PDS_PCH          21 09:44:40 05 mai 2017
  state           PDS_I             2 2
 1               PDS_PDS         145 
  address         PDS_PCH          19 10.253.30.27/63864
  type            PDS_PCH           4 TCP
  idle            PDS_I             3 61
  established     PDS_PCH          21 02:17:02 05 mai 2017
  lastrequest     PDS_PCH          21 09:43:39 05 mai 2017
  state           PDS_I             2 2
 2               PDS_PDS         143 
  address         PDS_PCH          18 10.19.21.14/60393
  type            PDS_PCH           4 TCP
  idle            PDS_I             2 0
  established     PDS_PCH          21 20:19:11 04 mai 2017
  lastrequest     PDS_PCH          21 09:44:40 05 mai 2017
  state           PDS_I             2 2
 3               PDS_PDS         140 
  address         PDS_PCH          14 0.0.0.0/48002
  type            PDS_PCH           4 TCP
  idle            PDS_I             2 0
  established     PDS_PCH          22 18:48:15 24 avr. 2017
  lastrequest     PDS_PCH          21 09:44:40 05 mai 2017
  state           PDS_I             2 2
spooler_capabilities PDS_PDS          77 
 per_queue_timeout PDS_I             2 1
 temp_queue_heartbeat PDS_I             2 1
 get_queue_heartbeat PDS_I             2 1
```

And if you have to get the hub addr just do : 

```js
const HubMap = nodeuim.PDS.parse(stdoutStr);
console.log(HubMap.get('hubaddr'));
```