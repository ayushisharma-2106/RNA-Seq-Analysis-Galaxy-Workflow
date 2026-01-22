# RNA-Seq-Analysis-Galaxy-Workflow
End-to-end RNA-Seq data analysis workflow using Galaxy, including quality control, trimming, read mapping, quantification, and differential gene expression analysis.
# RNA-Seq Analysis Workflow using Galaxy
#*Author:* Ayushi
### 1. Data Acquisition & Setup
* *Download Data:* Datasets were sourced from [Zenodo](https://zenodo.org/records/4249555).
* *Upload to Galaxy:* Imported the four raw datasets: 
  * *SRR1552444, SRR1552445, SRR1552446, SRR1552447*
* *Organism:* The analysis is performed on *Mus musculus*.

### 2. Quality Control (Tool: FastQC)
* *Search Tool:* FastQC in the Galaxy toolbox.
* *Input:* Upload the raw sequencing files.
* *Settings:* Run with default options.
* *Outputs:* Two files are generated: *RAW DATA* and *WEBPAGE*.
* *Analysis:* The Webpage file provides the quality metrics for the specific dataset.
* *Results* ![WhatsApp Image 2026-01-22 at 5 52 51 PM](https://github.com/user-attachments/assets/f2b8861e-3a4c-4e8d-ad36-d35786315fe1)
![WhatsApp Image 2026-01-22 at 5 53 43 PM](https://github.com/user-attachments/assets/a145aac6-d6b3-4614-8eed-b79e32619ce2)
![WhatsApp Image 2026-01-22 at 5 54 07 PM](https://github.com/user-attachments/assets/8f4bbe40-07bc-4fc5-8b7c-9cb13f4bd214)
![WhatsApp Image 2026-01-22 at 5 54 46 PM](https://github.com/user-attachments/assets/9968e1fd-b653-4fdd-88de-e1eba3c7d3e1)
![WhatsApp Image 2026-01-22 at 5 55 12 PM](https://github.com/user-attachments/assets/83609b53-2e67-42ce-9db3-df97bcbd1cff)
![WhatsApp Image 2026-01-22 at 5 56 19 PM](https://github.com/user-attachments/assets/31f52b3c-52f1-422b-9fa3-cfa16c558048)
![WhatsApp Image 2026-01-22 at 5 56 39 PM](https://github.com/user-attachments/assets/d5a11742-c1f0-4920-a609-c5adcc895e71)
![WhatsApp Image 2026-01-22 at 5 56 53 PM](https://github.com/user-attachments/assets/3f395ffb-e063-485a-9db2-8945c412f070)
![WhatsApp Image 2026-01-22 at 5 57 19 PM](https://github.com/user-attachments/assets/754576cb-7cdd-4e55-a2e2-a84f958aa1bd)



### 3. Adapter Trimming (Tool: Trim Galore!)
* *Search Tool:* Trim Galore! in the toolbox.
* *Input:* Select the files previously processed by FastQC.
* *Settings:* * Switch Trimming Settings to *Full parameter list*.
  * Enable the *Generation of a report file*.
* *Outputs:* Two files are generated: *REPORT FILE* and *TRIMMED READS*.
* *Post-Trimming:* Perform another FastQC check on the Trimmed Reads to verify improvement.
* *Results* ![WhatsApp Image 2026-01-22 at 5 59 11 PM](https://github.com/user-attachments/assets/b7c20902-1b62-4b84-a0b5-e9fdaf95728d)



  ### 4. Read Mapping (Tool: Bowtie2)
* *Input:* Use the *Trimmed Reads*.
* *Settings:*
  * Write aligned reads: *Yes*
  * Reference Genome: *Mouse: mm10*
  * Analysis Mode: *Full parameter list*
  * Output SAM file: *Yes*
  * Suppress SAM header: *Yes*
  * Save mapping statistics: *Yes*
* *Outputs:* Three files are generated: *ALIGNMENT READS, **ALIGNMENTS, and **MAPPING STATS*.
* *Batch Processing:* Repeat this procedure for all 4 raw datasets (using the multimedia option to upload multiple files).
* *Results* <img width="737" height="457" alt="image" src="https://github.com/user-attachments/assets/f4884490-9509-49eb-9913-e936af805db0" />



### 5. Read Quantification (Tool: featureCounts)
* *Input:* Results from the Bowtie2 alignment.
* *Settings:*
  * Gene Annotation File: Use *featureCounts built-in*.
  * *Advanced Options:* Enable *Include multimapping reads (-M)* and *Include overlapping reads (-O)*.
* *Outputs:* Two files are generated: *COUNTS* and *SUMMARY*.
* *Batch Processing:* Repeat for all 4 datasets to generate counts for each.
* *Results* ![WhatsApp Image 2026-01-22 at 6 02 23 PM](https://github.com/user-attachments/assets/f211919f-2d80-4f4e-867d-9766657f6fc1)




### 6. Differential Expression Analysis (Tool: DESeq2)
* *Factor Name:* LUMINAL-CELLS-VIRGIN-18DP
* *Factor Level 1 (VIRGIN):* Upload featureCounts results for *SRR1552444* and *SRR1552445*.
* *Factor Level 2 (18DP):* Upload featureCounts results for *SRR1552446* and *SRR1552447*.
* *Advanced Options:* * Go to Output Options -> *Output Selector*.
  * Check the box for *Output normalized counts*.
* *Outputs:* Three files are generated: *RESULT FILE, **PLOTS, and **NORMALISED COUNTS FILE*
* *Results* ![WhatsApp Image 2026-01-22 at 6 03 25 PM](https://github.com/user-attachments/assets/05233b0b-e29f-4704-a511-0746b166c86e)
![WhatsApp Image 2026-01-22 at 6 03 36 PM](https://github.com/user-attachments/assets/dc882e69-5fb4-4a6c-b868-398d2db49f31)
<img width="831" height="827" alt="image" src="https://github.com/user-attachments/assets/4f172469-a161-4ddd-9c86-cca96d53f3cb" />
<img width="836" height="825" alt="image" src="https://github.com/user-attachments/assets/97352f50-3d66-40f8-ba1c-e38bb411eb18" />
<img width="830" height="827" alt="image" src="https://github.com/user-attachments/assets/4acce43b-2588-4a3c-be8d-ef20484a306c" />
