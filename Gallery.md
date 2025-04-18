
Plotsr can generate different layouts of plots. Here, we showcase some of the most commonly used layouts. These examples use the files in the [example](https://github.com/schneebergerlab/plotsr/tree/master/example) folder.

### Standard plot with all chromosomes, markers, and tracks.

```
# Horizontal
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R1.png -W 7 -H 10 -f 8 --cfg base.cfg --markers markers.bed
```
<img src="R1.png" width="200" height="300" alt="R1:standard plot">

```
# Vertical
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R2.png -W 7 -H 10 -f 8 --cfg base.cfg --markers markers.bed -v
```
<img src="R2.png" width="300" height="200" alt="R2:standard plot vertical">



### Subsetting chromosomes: plot only some of the chromosomes
```
# Horizontal
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R3 -W 7 -H 10 -f 8 --cfg base.cfg --chr Chr1 --chr Chr3 --chr Chr4 --markers markers.bed
```
<img src="R3.png" width="200" height="300" alt="R3: subsetting horizontal">

```
# Vertical
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R4 -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed --chr Chr1 --chr Chr3 --chr Chr4
```
<img src="R4.png" width="300" height="200" alt="R4: subsetting vertical">


### Visualising a specific region
```
# Horizontal
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R5 -W 7 -H 10 -f 8 --cfg base.cfg --reg col-0:Chr3:6600000-10000000 --markers markers.bed
```
<img src="R5.png" width="200" height="300" alt="R5: zooming">

```
# Vertical
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R6 -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed --reg col-0:Chr3:6600000-10000000
```
<img src="R6.png" width="300" height="200" alt="R6: zooming vertical">


### Visual chromosomes adjacent to each other allowing visualisation of inter-chromosomal rearrangement
```
# Horizontal
plotsr --itx --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.7 -o R7 -W 7 -H 10 -f 8 --cfg base.cfg --markers markers.bed
```
<img src="R7.png" width="200" height="300" alt="R7: ITX">

```
# Vertical
plotsr --itx --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.7 -o R8 -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed
```
<img src="R8.png" width="300" height="200" alt="R8: ITX vertical">




	


## Below are examples of different configuration in which the chromosomes can be seected and visualised
# STACKED
# R1
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R1 -W 7 -H 10 -f 8 --cfg base.cfg --markers markers.bed
# R2
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R2 -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed
# R3
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R3 -W 7 -H 10 -f 8 --cfg base.cfg --chr Chr1 --chr Chr3 --chr Chr4 --markers markers.bed
# R4
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R4 -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed --chr Chr1 --chr Chr3 --chr Chr4
# R5
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R5 -W 7 -H 10 -f 8 --cfg base.cfg --reg col-0:Chr3:6600000-10000000 --markers markers.bed
# R6
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R6 -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed --reg col-0:Chr3:6600000-10000000

# ITX
# R7
plotsr --itx --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.7 -o R7 -W 7 -H 10 -f 8 --cfg base.cfg --markers markers.bed
# R8
plotsr --itx --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.7 -o R8 -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed
# R9
plotsr --itx --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.7 -o R9 -W 7 -H 10 -f 8 --cfg base.cfg --chr Chr1 --chr Chr3 --chr Chr4 --markers markers.bed
# R10
plotsr --itx --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.7 -o R10 -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed --chr Chr1 --chr Chr3 --chr Chr4
 

