- **TS Reader** is a Virtual Frontend with File input
- **Child PIPE - TS Reader** is a Virtual Frontend with PIPE input
   - enable this Frontend by starting SatPI with `--childpipe <number>` where _number_ is the amount of frontends
   - add `&pcrtimer=0` to command of ChildPIPE to use PCR time from stream
   - add `&pcrtimer=1` to command of ChildPIPE to force the use of time base read<br> (Time-interval is `150 us + 1`; where the `1` can be changed to any positive number which represents the increment in microseconds)
- **Streamer** is a Virtual Frontend with NETWORK input

<br>

**NOTE:**<br>
_Child PIPE_ and _File TS Reader_ will only work in combination with Translation, see for examples [mapping.m3u](https://github.com/Barracuda09/SATPI/blob/master/mapping.m3u).<br>
If you want to use it directly by HTTP/RTSP, use command argument `--enable-unsecure-frontends` to start SatPI
 