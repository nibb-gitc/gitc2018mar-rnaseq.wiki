# Case study 2: Genome-based RNA-Seq pipeline

アラビドプシス(Arabidopsis thaliana)のRNA-seqを行った。ライブラリは2D sample (2days dark conditionで生育させた黄色芽生え)と2D2L sample (その後さらに2days light conditionで生育させた緑化芽生え）でそれぞれsampling duplicateを３つ用意した。シーケンスはpaired-end（インサートの両端を読む）で101bpシークエンスしたものを事前にpre-processing (cutadapt処理済)している。

これらのdataを用いて、HISAT2 -> StringTie -> edgeR のパイプラインで DEG (differential expressed genes)を明らかにせよ。

マッピング結果をIGVで可視化し、DEGのを確認せよ。

## Data

Input reads

(ファイルは、~/data/KY/genome_base/　にある)

* condition Dark, rep#1:　2D_rep1_R1.fastq, 2D_rep1_R2.fastq [R1: Read1 (Fwd); R2: Read2 (Rev) 以下同様]
* condition Dark, rep#2:　2D_rep2_R1.fastq, 2D_rep2_R2.fastq
* condition Dark, rep#3: 2D_rep3_R1.fastq, 2D_rep3_R2.fastq
* condition Light, rep#1: 2D2L_rep1_R1.fastq, 2D2L_rep1_R2.fastq
* condition Light, rep#2: 2D2L_rep2_R1.fastq, 2D2L_rep2_R2.fastq
* condition Light, rep#3: 2D2L_rep3_R1.fastq, 2D2L_rep3_R2.fastq

Reference

* genome sequence: genome.fa
* gene annotation: genes.gtf


Software

* hisat2 (installed)
* stringtie (installed)
* samtools (installed)
*


## Setup
### Setup environment

case2 ディレクトリをつくり、以下の解析はその下で作業しよう。

```
$ mkdir case2
$ cd case2
```

### Sequence reads

''less'' などのコマンドで、 2D_ref1_R1.fastq の内容を確認する。

注）Pre-processing済みであることが分かる。



## Mapping with hisat2

### Build hisat2 index from reference genome

```
hisat2-build genome.fa genome
```

### Run hisat2


```
$ hisat2 -p 4 --dta -x genome -1 2D_rep1_R1.fastq -2 2D_rep1_R2.fastq -S 2D_rep1.sam
```

他の５つも同様に。

```
$ hisat2 -p 4 --dta -x genome -1 2D_rep2_R1.fastq -2 2D_rep2_R2.fastq -S 2D_rep2.sam
$ hisat2 -p 4 --dta -x genome -1 2D_rep3_R1.fastq -2 2D_rep3_R2.fastq -S 2D_rep3.sam
$ hisat2 -p 4 --dta -x genome -1 2D2L_rep1_R1.fastq -2 2D2L_rep1_R2.fastq -S 2D2L_rep1.sam
$ hisat2 -p 4 --dta -x genome -1 2D2L_rep2_R1.fastq -2 2D2L_rep2_R2.fastq -S 2D2L_rep2.sam
$ hisat2 -p 4 --dta -x genome -1 2D2L_rep3_R1.fastq -2 2D2L_rep3_R2.fastq -S 2D2L_rep3.sam
```

*-p は使うCPU coreを指定するオプション。使用するコンピュータのスペックに合わせて。

## Inspect Results

hisat2実行時にmapping rateがレポートされる。これは記録しておくとよい。

## Convert SAM to BAM

```
samtools sort -@4 -o 2D_rep1.sorted.bam  2D_rep1.sam
samtools index 2D_rep1.sorted.bam
```

他の５つも同様。ちなみに、シェルスクリプトで６つ自動で処理するには以下のようにする。
```bash
for f in *sam
do 
  samtools sort -o `basename $f .sam`.sorted.bam $f
done

for f in *bam
do
  samtools index $f
done
```


### IGV

IGV で可視化。

1. IGVを立上げる。

2. 左上のプルダウンメニューから ? を選ぶ。<ゲノムを作成する必要あり？＞

3.メニュー　File > Load from File ... => ? を選択

4. 適当にズームアップする。

<img src="https://raw.githubusercontent.com/nibb-gitc/gitc2015a-rnaseq/master/images4wiki/ws_2012_000661.png" width="320"> ＜山口さん、見栄えの良いところのスクリーンショットとってください。＞


## Counting with StringTie

```
$ stringtie -e -B -p 4 -G genes.gtf -o stringtie_count/2D_rep1/2D_rep1.gtf 2D_rep1.sorted.bam
$ stringtie -e -B -p 4 -G genes.gtf -o stringtie_count/2D_rep2/2D_rep2.gtf 2D_rep2.sorted.bam
$ stringtie -e -B -p 4 -G genes.gtf -o stringtie_count/2D_rep3/2D_rep3.gtf 2D_rep3.sorted.bam
$ stringtie -e -B -p 4 -G genes.gtf -o stringtie_count/2D2L_rep1/2D2L_rep1.gtf 2D2L_rep1.sorted.bam
$ stringtie -e -B -p 4 -G genes.gtf -o stringtie_count/2D2L_rep2/2D2L_rep2.gtf 2D2L_rep2.sorted.bam
$ stringtie -e -B -p 4 -G genes.gtf -o stringtie_count/2D2L_rep3/2D2L_rep3.gtf 2D2L_rep3.sorted.bam
```

less コマンドstringtie_count/2D2L_rep2/2D2L_rep2.gtf 等gtfの中身を確認しておく。


## Build count matrix

prepDE.py を使う。(stringtie開発者がedgeR / DEseq2用に提供)

```
$ python prepDE.py -i stringtie_count
```
Results => transcript_count_matrix.csv, gene_count_matrix.csv

less コマンドで確認


## DEG test using edgeR
```R
> dat <- read.csv("gene_count_matrix.csv", row.names=1)
> head(dat)
          X2D2L_rep1 X2D2L_rep2 X2D2L_rep3 X2D_rep1 X2D_rep2 X2D_rep3
AT4G22890        296        204        204       20       22       17
AT1G38440          0          0          0        0        0        0
AT3G27910          0          0          0        0        0        0
AT1G06620          3          0          6        0        3        4
AT5G54067          0          0          0        0        0        0
AT2G34630         52         13         10        9        0        3

group <- c(rep("2D2L", 3), rep("2D", 3))
D <- DGEList(dat, group=group)
D <- calcNormFactors(D)
D <- estimateCommonDisp(D)
D <- estimateTagwiseDisp(D)

> de.2D.vs.2D2L <- exactTest(D, pair=c("2D", "2D2L"))
> topTags(de.2D.vs.2D2L)
Comparison of groups:  2D2L-2D
               logFC    logCPM        PValue           FDR
AT2G34430  10.407862 10.708836 2.722476e-110 9.148063e-106
AT5G54190 -12.947382  9.462160 7.242338e-103  1.216785e-98
AT3G01500   4.707974 11.032867  9.737231e-98  1.090635e-93
AT2G38530  -5.485669 11.601129  1.773318e-97  1.489675e-93
AT5G54770   6.869227 10.780624  3.379061e-91  2.270864e-87
AT3G21720  -6.540733 11.652207  7.167374e-88  4.013968e-84
AT3G54890   5.097595 11.400061  2.520161e-86  1.209749e-82
AT1G73120 -11.504585  8.026029  3.565484e-80  1.497592e-76
AT4G14130  -6.562635  9.461145  3.723257e-79  1.390099e-75
AT2G05070   5.396477  9.093835  2.557098e-77  8.592362e-74

> tmp <- topTags(de.2D.vs.2D2L, n=nrow(de.2D.vs.2D2L))
> write.table(tmp$table, "de.2D.vs.2D2L.txt", sep="\t", quote=F)
```

### Q: How many genes are differentially expressed?

<img src="https://raw.githubusercontent.com/nibb-gitc/gitc2015a-rnaseq/master/images4wiki/ws_2012_000662.png" width="320">

### Q: Scatter plot やMA plotを書いてみよう

### Q: テキスト後半　p.34を参考にスクリプトを用いてデータ抽出しよう



##おまけ

今回のトレーニングコースはシェルスクリプトにはほとんど触れなかったが、以下参考として挙げておく。
### Q: 解析の自動化

解析をできる限り自動化できるよう、シェルスクリプトを考えよう。

例）正規表現を用いたsed等を活用することでファイル名を取り出すことができる。以下のスクリプトで実行フォルダー内にあるfastqのpaired endのデータをcutadapt -> tophat -> cufflinksの順で解析できる。繰り返し作業となる部分はこのように進め、over nightで実行すれば良い。

~~~
UNIV_ADAPTER_COMP=AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT
IDX_CONS=AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC
QV=30
O=7
MINCUT=50

NCPU=8
GTF=/home/kyamaguc/my_ref/Arabidopsis_thaliana/Ensembl/TAIR10/Annotation/Genes/genes.gtf
BOWTIE2INDEX=/home/kyamaguc/my_ref/Arabidopsis_thaliana/Ensembl/TAIR10/Sequence/Bowtie2Index/genome
FASTA=/home/kyamaguc/my_ref/Arabidopsis_thaliana/Ensembl/TAIR10/Sequence/Bowtie2Index/genome.fa

for j in *_R1.fastq

do

k=`echo $j|sed -e 's/_R1.*//'`

INPUT1=$k\_R1.fastq
INPUT2=$k\_R2.fastq

OUTPUT1=$INPUT1\.clnq_$QV\_$O\_$MINCUT.fastq
OUTPUT2=$INPUT2\.clnq_$QV\_$O\_$MINCUT.fastq

cutadapt \
-q $QV \
-O $O \
-a $IDX_CONS \
-A $UNIV_ADAPTER_COMP \
--minimum-length $MINCUT \
-o $OUTPUT1 \
-p $OUTPUT2 \
$INPUT1 \
$INPUT2

SEQ1=$INPUT1\.clnq_$QV\_$O\_$MINCUT.fastq
SEQ2=$INPUT2\.clnq_$QV\_$O\_$MINCUT.fastq
OUT=$k

tophat \
-p $NCPU \
-G $GTF \
-o $OUT \
$BOWTIE2INDEX \
$SEQ1 \
$SEQ2

cufflinks \
-p $NCPU \
-o $OUT \
-G $GTF \
-b $FASTA \
-u \
$k/accepted_hits.bam

done
~~~



## Links

* http://tophat.cbcb.umd.edu/ |TopHat
* http://cufflinks.cbcb.umd.edu/ |CuffLinks

## Notes

参考

Trapnell, C. et al. Differential gene and transcript expression analysis of RNA-seq experiments with TopHat and Cufflinks. Nat Protoc 7, 562–578 (2012).

