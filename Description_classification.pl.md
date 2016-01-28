### 1.Read settings from settings.ini (created on the first stage)

```ini
[general]
projectname = Test #name
projpath = c:\test #path to the project directory
metricspath = c:\test\metrics #path to the directory contains metrics in tiles subfolders 
cpp = C:\NextGIS_QGIS\MinGW\bin\x86_64-w64-mingw32-g++.exe #path to compilier
treeJ=C:\NextGIS_QGIS\UMD\tree.exe #path to tree builder
threads = 1 # number of parallel processes (depends of processers number)
treethreads = 7 # number of parallel processes for trees (depends of processers number)
memsize = 1600000000 #memory allocation
sampling = 20 #sampling rate (in %) for each tree
maxtrees = 7 #maximum number of trees
ulxgrid = 73095 #upper left corner x (in projection units) !!!NOT USED IN LAST UMD METRIC VERSION 
ulygrid = 5439495 #upper left corner y (in projection units) !!!NOT USED IN LAST UMD METRIC VERSION 
tileside = 2000 #tile size in pixels !!!IN LAST VERSION 4000
tilebuffer = 2 #tile buffer 
pixelsize = 30 #pixel size !!!IN LAST VERSION in decimal degree units (0.00025)
ignore pf flags = 13,14,15 #[optional] ignore water/permanent snow and some other mask
tiles = c:\test\metrics\001_002 #[optional] select special tiles
metrics = av90max_b5,av90max_b4,av90max_b3 #[optional] select special list of used metrics 
maskfile = c:\test\mask #[optional] mask file
resultfile = c:\test\out.vrt #[optional] result .vrt files 
maskclass = 2 #[optional] mask value
```

### 2.Get tiles list, get metric list, calculate extent and rasterize sample data (target/background.shp) 

```perl
@tilelist=readpipe("dir $metrics /A:D /O:N /B"); foreach (@tilelist) {chomp;} #read metric dir
...
# if not specific metric list exist, used default metrics from /config folder
$list="
";
if (-e "config/metric16u.txt") {
	open (DAT, "config/metric16u.txt") or return "no 16-bit u metrics list file";
	while (<DAT>){
		chomp($_);
		push (@list16u,$_);
		}
	close (DAT);
	$num16u=@list16u;
	}
 else {print ("Using default 16-bit u metrics list");
@list16u=split('\n',$list); shift(@list16u); $num16u=@list16u;}
#metric lists stored in .txt
open (OUT, ">metric_list.txt");
print OUT"X1\ttraining\n"; $inc=2;
foreach (@mainlist){print OUT "X$inc\t$_\n"; ++$inc;}
foreach (@diff){($out,$in1,$in2)=split('\,',$_); print OUT "X$inc\t$out\n"; ++$inc; print OUT "X$inc\t$out\_3x3\n"; ++$inc; print OUT "X$inc\t$out\_5x5\n"; ++$inc;}
foreach (@list16s) {print OUT "X$inc\t$_\n"; ++$inc;}
foreach (@list16u) {print OUT "X$inc\t$_\n"; ++$inc; print OUT "X$inc\t$_\_3x3\n"; ++$inc; print OUT "X$inc\t$_\_5x5\n"; ++$inc;}
foreach (@list32r) {print OUT "X$inc\t$_\n"; ++$inc;}
close (OUT);
```
NOTE: metrics has different data types (16 short,16 uint etc), Also created differens between metric list (@diff), for example: diffmedfirst_NDVI= medfirst_NDVI-medlast_NDVI 

```perl
for my $tile (@tilelist)
{
$h=substr $tile,0,3; # push(@harray, $h);
$v=substr $tile,4,3; #push(@varray, $v);
#print "$hmin, $vmin, $hmax, $vmax\n";
print "Rasterize background samples for $tile tile.\n";
$ulx=$ulxgrid+$h*$tileside*$pixelsize;
$uly=$ulygrid-$v*$tileside*$pixelsize;
$lrx=$ulx+$tileside*$pixelsize;
$lry=$uly-$tileside*$pixelsize;

print "gdal_rasterize -burn 1 -of EHdr -ot Byte -te $ulx $lry $lrx $uly -ts $tileside $tileside -l background $proj\\background.shp $proj\\$tile.bil  \n";
system("gdal_rasterize -burn 1 -of EHdr -ot Byte -te $ulx $lry $lrx $uly -ts $tileside $tileside -l background $proj\\background.shp $proj\\$tile.bil");
print "Rasterize target samples for $tile tile.\n";
print "gdal_rasterize -burn 2 -l target $proj\\target.shp $proj\\$tile.bil  \n";
system("gdal_rasterize -burn 2 -l target $proj\\target.shp $proj\\$tile.bil");
}
```

