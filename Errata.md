## NGS 基本フォーマットとツール 復習と補足

#### 印刷教材 p10「Bedtools」
- 誤：eco_o130_cds.gff
- 正：eco_o139_cds.gff

## RNA-seq の解析パイプライン：基礎

#### 印刷教材 p74「Let's try: data import and quick check」
- 誤：head(arab2)
- 正：head(dat)

## ex5

#### 印刷教材 p94 「Inspect DE result」
- 誤： > detab[(detab$logFC > log2(2) & datab$FDR < 0.05),]
- 正： > detab[(detab$logFC > log2(5) & datab$FDR < 0.01),]