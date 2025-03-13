# Database Documentation

## Database Overview

The Aggregated Gut Viral Catalog (AVrC) is a comprehensive resource addressing the gap in gut virome research by harmonizing and aggregating previous mining efforts. This unified catalog enables exploration of human gut viral diversity and facilitates comparison of newly discovered viral sequences against previous efforts.

## Data Sources

The AVrC v1 contains harmonized and merged viral sequences from the following sources:

- IMG/Vr (Camargo, Nayfach, et al. 2023) - Human gut subset downloaded on 01.12.24
- Gut Virome Database (GVD) (Gregory et al. 2020)
- Gut Phage Database (GPD) (Camarillo-Guerrero et al. 2021)
- Metagenomic Gut Virus (MGV) (Nayfach, Páez-Espino, et al. 2021)
- Cenote Human Virome Database (CHVD) (Tisza and Buck 2021) - Subset of viral sequences marked as "Gut"
- COPSAC infant phages (Shah et al. 2023)
- Gut Phages (KGP) (Benler et al. 2021)
- Japanese 4D catalogue (Nishijima et al. 2022)
- Danish Enteric Virome Catalog (DEVoC) (Van Espen et al. 2021)

Additionally, 12 large-scale infant studies (> 7,000 samples) were screened and the putative viral sequences included in the catalogue (PRJNA345144, PRJEB32135, PRJEB6456, PRJNA384716, PRJNA473126, PRJNA290380, PRJEB42363, PRJNA695570, PRJEB32631, PRJNA497734, PRJNA489090, PRJEB70237).

## Database Format

The AVrC database is available in:
- CSV format (database_csv folder)
- SQLite format (AVrC_V1.db)

Both formats contain the same tables and information. Throughout the database, sequences are named with a unique identifier "contig_id" that serves as a primary key in the relational database.

## Database Structure

### 1. Sequence Table

**File names:**
- CSV: "AvRCv1.SequenceTable.csv"
- SQL: "SequenceTable"

**Field descriptions:**
- contig_id = Unique identifier of all viral sequences in the AVrC database
- Orig_ID = If applicable, original sequence ID in the original catalogue of data source
- source = Source of the viral sequence
- vOTU_ID = AVrC species-level viral OTU unique ID
- representative = Sequence ID of the representative sequence of the vOTU

### 2. Tools Tables

Collection of tables providing the raw sequence annotation obtained by different viral annotation tools. Each table contains the software version and database version used for the annotation.

**File names:**
- CheckV -- CSV: "AvRCv1.Tools_CheckV.csv" / SQL: "Tools_CheckV"
- GeNomad Plasmid annotation -- CSV: "AvRCv1.Tools_GenomadP.csv" / SQL: "Tools_GenomadP"
- GeNomad Viral annotation -- CSV: "AvRCv1.Tools_GenomadV.csv" / SQL: "Tools_GenomadV"
- iPhop -- CSV: "AvRCv1.Tools_iPHoP.csv" / SQL: "Tools_iPhop"
- PhaGCN -- CSV: "AvRCv1.Tools_PhaGCN.csv" / SQL: "Tools_PhaGCN"
- PhaTyp -- CSV: "AvRCv1.Tools_PhaTyp.csv" / SQL: "Tools_PhaTyp"

**Field descriptions:**
- contig_id = Unique identifier of all viral sequences in the AVrC database
- source = Source of the viral sequence
- vOTU_ID = AVrC species-level viral OTU unique ID
- software_version = Version of the software used for the annotation
- database_version = Version of the database used for the annotation (when applicable)

Users can find field descriptions for each tool's raw output in each tool's respective GitHub repositories and documentation.

### 3. Merged Tables - Sequence Quality

Collection of tables providing merged annotation obtained from different viral annotation tools. The "Sequence Quality" merged table gives an overview of viral sequence quality.

**File names:**
- CSV: "AvRCv1.Merged_Quality.csv"
- SQL: "Merged_Quality"

**Field descriptions:**
- contig_id = Unique identifier of all viral sequences in the AVrC database
- vOTU_ID = AVrC species-level viral OTU unique ID
- checkv_quality = Quality category of the sequence, as defined by CheckV
- contig_length = length of the viral sequence
- plasmid_score = Plasmid score classification as defined by GeNomad
- Plasmid = The sequence was classified as a potential plasmid sequence by GeNomad

### 4. Merged Tables - Viral Description

Collection of tables providing merged annotation obtained from different viral annotation tools. The "Viral description" merged table gives an overview of the viral predicted taxonomy and lifestyle.

**File names:**
- CSV: "AvRCv1.Merged_ViralDesc.csv"
- SQL: "Merged_ViralDesc"

**Field descriptions:**
- contig_id = Unique identifier of all viral sequences in the AVrC database
- vOTU_ID = AVrC species-level viral OTU unique ID
- pred_lifestyle = Viral lifestyle predicted by PhaTyp, CheckV and GeNomad (see below)
- Realm, Kingdom, Phylum, Class, Order, Family = Viral taxonomy predicted by GeNomad

**Inference of the viral Lifestyle:**
The putative viral lifestyle strategy was determined using PhaTyp as well as the annotations derived from CheckV and geNomad. Briefly, four categories were generated:
- temperate (PhaTyp classifies the sequence as temperate with a score of >= 0.7 or CheckV and geNomad predict a prophage sequence)
- uncertain temperate (PhaTyp classifies the sequence as temperate with a score of < 0.7)
- virulent (PhaTyp classifies the sequence as virulent with a score of >= 0.7)
- uncertain virulent (PhaTyp classifies the sequence as virulent with a score of < 0.7)

### 5. Merged Tables - Viral Host

Collection of tables providing merged annotation obtained from different viral annotation tools. The "Viral Host" merged table gives an overview of the viral predicted hosts. Note that each sequence may be associated with several putative hosts.

**File names:**
- CSV: "AvRCv1.Merged_PredictedHosts.csv"
- SQL: "Merged_PredictedHosts"

**Field descriptions:**
- contig_id = Unique identifier of all viral sequences in the AVrC database
- vOTU_ID = AVrC species-level viral OTU unique ID
- Host_Domain, Host_Phylum, Host_Class, Host_Order, Host_Family, Host_Genus = Taxonomic classification of the predicted hosts obtained by iPhop

## AVrC Fasta Sequences

The complete dataset of 1,018,941 unique sequences is available as a fasta format in the file "AVrCv1_allsequences.fasta". The "AVrCv1_allrepresentatives.fasta" is a fasta format file containing the 449,859 representative sequences obtained for each vOTU. The fasta sequence header for these files match the contig_id in the AVrC database tables.

## Database Access

### Direct Download Options

The AVrC database is available for download through Zenodo: [https://doi.org/10.5281/zenodo.11426065](https://doi.org/10.5281/zenodo.11426065)

The complete database package includes:
- Full sequence files (FASTA format)
- Metadata tables (CSV format)
- SQLite database file (AVrC_V1.db)

For users who prefer not to download the entire database, we recommend using the AVrC Toolkit's `download` command, which provides a streamlined way to access the database and its subsets.

### Available Subsets

To facilitate usage with different storage and computational constraints, AVrC offers pre-filtered subsets:

1. **Complete Dataset (all)**
   - All 449,859 representative vOTU sequences
   - Full metadata and annotations
   - Recommended for comprehensive analyses with adequate computational resources

2. **High-Quality Subset (hq)**
   - 130,092 representative vOTU sequences classified as "Complete" or "High Quality" by CheckV
   - Ideal for applications requiring higher confidence in viral sequence completeness
   - Located in AVrC_subset1_HQ folder

3. **Bacteriophage Subset (phage)**
   - 380,747 representative vOTU sequences classified as belonging to bacteriophage phyla
   - Specifically includes "Uroviricota", "Phixviricota", "Hofneiviricota" phyla
   - Useful for phage-focused studies
   - Located in AVrC_subset2_Bacterio folder

### SQLite and CSV Formats Usage

The AVrC database is provided in both SQLite and CSV formats to accommodate different workflow preferences:

**SQLite Format (AVrC_V1.db)**
- Self-contained, cross-platform database file
- Allows complex queries and joins across tables

Example SQLite usage in Python:
```python
import sqlite3

# Connect to the database
conn = sqlite3.connect('AVrC_V1.db')
cursor = conn.cursor()

# Example query: Find high-quality sequences from a specific phylum
query = """
SELECT s.contig_id, s.vOTU_ID, q.contig_length, v.Phylum 
FROM SequenceTable s
JOIN Merged_Quality q ON s.contig_id = q.contig_id
JOIN Merged_ViralDesc v ON s.contig_id = v.contig_id
WHERE q.checkv_quality = 'High-quality' AND v.Phylum = 'Uroviricota'
"""
cursor.execute(query)
results = cursor.fetchall()

# Close connection
conn.close()
```

**CSV Format (database_csv folder)**
- Simple, human-readable tabular format
- Easy to import into spreadsheet software or statistical packages
- Recommended for:
  - Quick data inspection and exploration
  - Compatibility with tools that don't support SQLite
  - One-off analyses of specific tables

Example CSV usage in Python:
```python
import pandas as pd

# Load tables
sequence_table = pd.read_csv('AvRCv1.SequenceTable.csv')
quality_table = pd.read_csv('AvRCv1.Merged_Quality.csv')
viral_desc_table = pd.read_csv('AvRCv1.Merged_ViralDesc.csv')

# Example: Merge tables and filter
merged_data = pd.merge(sequence_table, quality_table, on='contig_id')
merged_data = pd.merge(merged_data, viral_desc_table, on='contig_id')

# Filter for high-quality Uroviricota sequences
filtered_data = merged_data[
    (merged_data['checkv_quality'] == 'High-quality') & 
    (merged_data['Phylum'] == 'Uroviricota')
]
```

For most users, the AVrC Toolkit provides the most convenient way to interact with the database, handling downloads and filtering operations through a simple command-line interface.