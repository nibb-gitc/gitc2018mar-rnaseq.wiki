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

