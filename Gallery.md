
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
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R3.png -W 7 -H 10 -f 8 --cfg base.cfg --chr Chr1 --chr Chr3 --chr Chr4 --markers markers.bed
```
<img src="R3.png" width="200" height="300" alt="R3: subsetting horizontal">

```
# Vertical
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R4.png -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed --chr Chr1 --chr Chr3 --chr Chr4
```
<img src="R4.png" width="300" height="200" alt="R4: subsetting vertical">


### Visualising a specific region
```
# Horizontal
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R5.png -W 7 -H 10 -f 8 --cfg base.cfg --reg col-0:Chr3:6600000-10000000 --markers markers.bed
```
<img src="R5.png" width="200" height="300" alt="R5: zooming">

```
# Vertical
plotsr --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.5 -o R6.png -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed --reg col-0:Chr3:6600000-10000000
```
<img src="R6.png" width="300" height="200" alt="R6: zooming vertical">


### Visual chromosomes adjacent to each other allowing visualisation of inter-chromosomal rearrangement
```
# Horizontal
plotsr --itx --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.7 -o R7.png -W 7 -H 10 -f 8 --cfg base.cfg --markers markers.bed
```
<img src="R7.png" width="200" height="300" alt="R7: ITX">

```
# Vertical
plotsr --itx --sr col_lersyri.filtered.out --sr ler_cvisyri.filtered.out --sr cvi_erisyri.filtered.out  --genomes genomes.txt --tracks tracks.txt -S 0.7 -o R8.png -W 7 -H 10 -f 8 --cfg base.cfg -v --markers markers.bed
```
<img src="R8.png" width="300" height="200" alt="R8: ITX vertical">


Further customisations are also possible using the tags in the `genomes.txt`, `markers.bed`, and `tracks.txt` file. Additionally, plot level settings can be customised using the settings defined in the base.cfg file.


