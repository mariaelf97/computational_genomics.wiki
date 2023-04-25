Nanopore Assembly

Raven
`raven --threads 12 reads.fastq > contigs.fasta`
<br>
miniasm
`git clone git@github.com:rrwick/Minipolish.git` 
<br>
`./miniasm_and_minipolish.sh reads.fastq 12 > contigs.gfa` 
<br>
`any2fasta contigs.gfa > contigs.fasta`
<br>
`flye --nano-hq reads.fastq --out-dir assembly --threads 12`