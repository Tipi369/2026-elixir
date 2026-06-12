# The URL to the genome.
FASTA_URL=https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/848/505/GCF_000848505.1_ViralProj14703/GCF_000848505.1_ViralProj14703_genomic.fna.gz

# The URL to the annotation.
GFF_URL=https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/848/505/GCF_000848505.1_ViralProj14703/GCF_000848505.1_ViralProj14703_genomic.gff.gz

GENOME_NAME=ebola-mayinga
GENOME_FASTA=refs/${GENOME_NAME}.fasta
GENOME_GFF=refs/${GENOME_NAME}.gff

# SRR ID  of the sample to download
SRR=SRR1553425

# the name of the alignment BAM file
BAM=alignments/${SRR}.bam

# number of reads to download
LIMIT=100000

# The path to the read files.
READ1=reads/${SRR}_1.fastq
READ2=reads/${SRR}_2.fastq

# --------------------------DO NOT CHANGE BELOW THIS LINE -------------------------------------------------
# make the directories and download and unzip the fasta and gff files and index the genome for bwa
download:
	mkdir -p refs
	wget -O ${GENOME_FASTA}.gz ${FASTA_URL}
	wget -O ${GENOME_GFF}.gz ${GFF_URL}
	gunzip -f ${GENOME_FASTA}.gz
	gunzip -f ${GENOME_GFF}.gz
	bwa index ${GENOME_FASTA}	

# download the reads from SRA
getreads:
	mkdir -p reads
	fastq-dump -X ${LIMIT} --outdir reads --split-files ${SRR}

# Align the reads to the genome 
align:
	mkdir -p alignments
	bwa mem -t 4 ${GENOME_FASTA} ${READ1} ${READ2} | samtools view -Sb - > ${BAM}	
	samtools sort -o ${BAM} ${BAM}
	samtools index ${BAM}	
	samtools flagstat ${BAM}

# Run the Makefile to call variants. Insert your variables here to match the names you have
vcf: 
	 -f src/run/bcftools.mk \
    REF=refs/genome.fa \
    BAM=bam/alignment.bam \
    run


.PHONEY: download getreads align vcf



