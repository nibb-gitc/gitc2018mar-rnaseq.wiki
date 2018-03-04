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

less コマンドstringtie_count/2D2L_rep2/2D2L_rep2.gtfの中身を確認しておく。


## Build count matrix

prepDE.py を使う。(stringtie開発者がedgeR / DEseq2用に提供)


cuffmergeを実行
```
$ cuffmerge -p 4 -s genome.fa -g genes_chr4.gtf assemblies.txt
```
*genome.fa, genes.gtfはパスを指定すること

merged_asmフォルダー下にmerged.gtfファイルが作成された。

less コマンドで確認

## Run cuffdiff
merged.gtfに記載されたリストを元に集計させる。
```
cuffdiff -p 4 merged.gtf -o 2D_vs_2D2L \
~/top_cuff/2D_rep1/accepted_hits.bam,~/top_cuff/2D_rep2/accepted_hits.bam,~/top_cuff/2D_rep3/accepted_hits.bam \
~/top_cuff/2D2L_rep1/accepted_hits.bam,~/top_cuff/2D2L_rep2/accepted_hits.bam,~/top_cuff/2D2L_rep3/accepted_hits.bam
```

2D_vs_2D2L ディレクトリに結果が出力されるので確認してみよう。

（始めにあるGTFの記載に基づく解析なら、Run cufflinks, Run cuffmergeの部分はやる必要はない。）


## Explore the results

gene level での発現変動に興味があるので、見るべき結果ファイルは、

* gene_exp.diff
* genes.fpkm_tracking

tab区切りテキストなので、Excelに読み込ませることが可能。中身を確認しよう。
Excelのソート機能、フィルター機能を活用しよう。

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

