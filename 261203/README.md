# B210 + MAX2771 PocketSDR acquisition

<img src="2026-12-03-221354_2704x1050_scrot.png">

## B210 recording

The B210 stopped recording right at the time NISAR was broadcasting. Luckily
enough data were recorded to process an image: recording time from ``stat /tmp/*bin``:

```
  File: /tmp/1.bin
  Size: 1798390560	Blocks: 3512488    IO Block: 4096   regular file
Device: 0,41	Inode: 4720        Links: 1
Access: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2026-12-03 19:50:39.900906710 +0100
Modify: 2026-12-03 19:51:01.937494632 +0100
Change: 2026-12-03 19:51:01.937494632 +0100
 Birth: 2026-12-03 19:50:39.900906710 +0100
  File: /tmp/2.bin
  Size: 1798390560	Blocks: 3512488    IO Block: 4096   regular file
Device: 0,41	Inode: 4721        Links: 1
Access: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2026-12-03 19:50:39.900906710 +0100
Modify: 2026-12-03 19:51:01.937494632 +0100
Change: 2026-12-03 19:51:01.937494632 +0100
 Birth: 2026-12-03 19:50:39.900906710 +0100
```

<img src="b210_3.png">

and following the initial processing to identify when signals were received:
```
octave> 5*2*2*22e6
ans = 440000000
$ tail -c 440000000 /tmp/1.bin > 1cut.bin
$ tail -c 440000000 /tmp/2.bin > 2cut.bin
```

satellite-receiver plane map:

<img src="b210_alphabeta.png">

geographical coordinates projected map:

<img src="b210_xy.png">

## MAX2771 PocketSDR recording

Observations (X-axis is the time in seconds)

<img src="max2771_3.png">

```
octave> 35*24e6
ans = 840000000
octave> 15*24e6
ans = 360000000
cat 12.bin | head -c 840000000 | tail -c 360000000 > 12cut.bin
```

<img src="max2771_3zoom.png">
