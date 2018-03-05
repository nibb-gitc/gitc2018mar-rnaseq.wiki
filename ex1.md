# ex1: Genome-based RNA-seq pipeline (Mapping and Counting)

この練習問題では、Genome-based RNA-seq pipelineの前半部分、つまりmapping and countingの過程を練習する。

シロイヌナズナののRNA-seqを行った。ライブラリは1種類のみで、paird-end 101bpシークエンスを行った。これらのリードをシロイヌナズナゲノムにマッピングし、遺伝子ごとにカウントしたい。

戦略：hisat2でgenomeリファレンスにsplice-awareなマッピング。counting はStringTie を使う。

## Data

データファイルは、~/data/KY/genome-base 以下。

Input reads

* 4D_rep1_R1.fastq (Read1 (fwd))
* 4D_rep1_R2.fastq (Read2 (Rev))

Reference

* genome: genome.fa
* gene model: genes.gtf



## Setup

### Setup environment

ex1 ディレクトリをつくり、以下の解析はその下で作業しよう。


### Sequence reads

''less'' などのコマンドで、 シーケンスファイル（4D_rep1_R1.fastq）の内容を確認する。

注）本番の解析では、リード数の確認、フォーマットの確認、クオリティの確認などを行う。

### Reference sequence and annotation files

''genome.fa'', ''genes.gtf'' の内容をless などで確認する。

## Mapping

### Create index of reference

  $ hisat2-build reference.fasta  output_basename

* reference.fasta : referenceのfastaファイル。今回の場合は minimouse_mRNA.fa（のパス）
* output_basename : 生成するインデックスファイル群のbase nameを指定する。好きなbase nameを指定して良い。

たとえば
```
hisat2-build genome.fa genome
```
を実行すると、
```
genome.1.ht2
genome.2.ht2
genome.3.ht2
genome.4.ht2
genome.5.ht2
genome.6.ht2
genome.7.ht2
genome.8.ht2
```
の8つのファイルができる。

### Run hisat2

hisat2でマッピングしよう。

```
Usage: 
  hisat2 [options]* -x <bt2-idx> {-1 <m1> -2 <m2> | -U <r>} [-S <sam>]
```

bowtie2には様々なオプションがあるが今回は最低限のオプションだけを設定して実行する。どのようなオプションが利用可能かは、''bowtie2 -h'' で確認できる。また開発者ホームページに詳細な解説がある。本番の解析では、適切なオプションを適切なパラメータで実行しなければいけない。実際は、いくつかパラメータを振って試行錯誤することになる。

```
bowtie2 -a -p 4 -x myref -U IlluminaReads1.fq -S out.sam
```

* out.sam がマッピング結果 SAM format
* -p は使うCPUコア数。使用するコンピュータにあわせて設定する。
* [重要]-a はマルチマップ（複数リファレンスシーケンスへのマップ）を許し（デフォルトではマルチマップの場合スコアの最も高い１つだけが出力される）、それらを全て出力するオプション。この後eXpressでマルチマップを考慮した最尤法によるcount estimationを行うため、必須のオプション。

コマンドを実行するとしばらくして、

```
200000 reads; of these:
  200000 (100.00%) were unpaired; of these:
    114740 (57.37%) aligned 0 times
    68238 (34.12%) aligned exactly 1 time
    17022 (8.51%) aligned >1 times
42.63% overall alignment rate
```

のようなレポートが表示されて終了する。マッピング率など有用な情報なので、テキストファイルにコピー＆ペーストして保存しておくと良い。

### Inspect mapping results

計算が終わったら、どのようなファイルが生成されたか確認する。 (''ls -l''など)

out.sam の内容を確認しよう (''less, samtools''など).最初の約2万行はヘッダで、アライメントはそのあとに続く。

(example)
```
samtools view out.sam  |less -S
```


## SAM to BAM

mapping結果を可視化したりカウントしたり、様々な下流解析を行うために、SAMファイルをsort済のBAMに変換する。そしてインデクシングする。SAM <=> BAM の変換は、NGS解析ではよく行う作業なので必ず身に付けること。

```
$ samtools view -bS out.sam > out.bam
$ samtools sort -o out.sorted.bam out.bam
# => out.sorted.bam が生成される
$ samtools index out.sorted.bam
# => out.sorted.bam.bai が生成される
```


## Count estimation

eXpressを使って、transcriptごとにカウント

```
$ express -o express_outputs minimouse_mRNA.fa out.sam
```
(今回は練習のために、インプットのリード数を減らしているため、" WARNING: Not enough fragments" の警告が出るが、気にしない。)

results.xprs が結果ファイル。中身を確認しよう。
