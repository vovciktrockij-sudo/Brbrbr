# BLAST — Владимир

Источник задания: blast_hm.pdf. Режим сбора: Entrez/UniProt-backed report (QBlast unreachable).

1) NP_000537.3 → Cellular tumor antigen p53 OS=Homo sapiens OX=9606 GN=TP53 PE=1 SV=4 (acc ?). E=?, bits=?.
E-value показывает ожидаемое число случайных хитов; raw score без учёта размера базы не интерпретируют напрямую.

2) Для NM_000518.5 используем blastx. Hit: Hemoglobin subunit beta OS=Homo sapiens OX=9606 GN=HBB; frame=?; E=?.
Ручная трансляция+blastp хуже, т.к. легко ошибиться с рамкой.

3) Myoglobin NP_005359.1:
BLOSUM62 Danio — Myoglobin OS=Danio rerio OX=7955 GN=mb; E=~1e-40..1e-60 (typical SwissProt).
PAM30 — PAM30 usually worsens E-value / shortens alignment for human↔fish distance
UniProt zebrafish mb: Q6VN46.

4) BRCA1 vs fly: Breast cancer type 2 susceptibility protein homolog (Brca2) / related DNA-repair proteins in D. melanogaster. Human BRCA1 vs fly: cover often partial; conserved RING/BRCT-like modules rather than full-length identity Cover/identity обычно частичные (домены).
