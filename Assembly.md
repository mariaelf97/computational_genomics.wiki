Nanopore Assembly

Raven
`raven --threads 12 reads.fastq > contigs.fasta`

miniasm
`git clone git@github.com:rrwick/Minipolish.git`
`./miniasm_and_minipolish.sh reads.fastq 12 > contigs.gfa`
`any2fasta contigs.gfa > contigs.fasta`

`flye --nano-hq reads.fastq --out-dir assembly --threads 12`