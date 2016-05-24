###Vector Tiles

Now to generate some vector tiles (mbtiles) for a small region of edinburgh
```
murray@murray-VirtualBox:~/tl/bin$ ls
tl.js
~/tl/bin$ ./tl.js copy -z 1 -Z 14 -b "-3.246288 55.91083 -3.176422 55.948431" tmsource://../../osm-bright.tm2source  mbtiles://./out.mbtiles
```



Should get an output like this
```
2/1/1	20027
3/3/2	8781
4/7/4	5775
5/15/9	6672
6/31/19	27179
7/62/39	39555
8/125/79	58618
9/251/159	100661
10/502/319	84476
11/1005/638	82720
12/2011/1276	222660
12/2011/1277	106404
13/4022/2553	72255
13/4023/2553	64607
13/4022/2554	48600
13/4023/2554	40493
14/8044/5106	72462
14/8045/5106	101630
14/8046/5106	105938
14/8047/5106	72790
14/8044/5107	71368
14/8045/5107	81405
14/8046/5107	78586
14/8047/5107	95671
14/8044/5108	53031
14/8045/5108	69636
14/8046/5108	30910
14/8047/5108	47613
14/8044/5109	45863
14/8045/5109	50387
14/8046/5109	29583
14/8047/5109	37972
```

###Raster Tiles
To generate raster mbtiles you can use the same command with the tmstyle param and pass the location to a tm2 style.
```
./tl.js copy -z 6 -Z 6 -b "-3.1815719604 55.9403559607 -3.1609725952 55.9538132109"
 tmstyle://../../osm-bright.tm2  mbtiles://./out.mbtiles
```