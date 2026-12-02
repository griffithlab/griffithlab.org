---
layout: page-fullwidth
title: "Research"
meta_title: ""
subheadline: ""
teaser: ""
permalink: "/research/"
header:
    image_fullwidth: "genvis-dna-bg_optimized_v1a.png"
---

<div data-magellan-expedition="fixed">
  <ul class="sub-nav">
    <li data-magellan-arrival="Overview"><a href="#Overview">Overview</a></li>
    <li data-magellan-arrival="Breast_cancer_genomics"><a href="#Breast_cancer_genomics">Breast cancer</a></li>
    <li data-magellan-arrival="Liver_cancer_genomics"><a href="#Liver_cancer_genomics">Liver cancer</a></li>
    <li data-magellan-arrival="Lung_cancer_genomics"><a href="#Lung_cancer_genomics">Lung cancer</a></li>
    <li data-magellan-arrival="Lymphoma_genomics"><a href="#Lymphoma_genomics">Lymphoma</a></li>
    <li data-magellan-arrival="Head_and_neck_cancer_genomics"><a href="#Head_and_neck_cancer_genomics">Head and neck</a></li>
    <li data-magellan-arrival="Cancer_models"><a href="#Cancer_models">Cancer models</a></li>
    <li data-magellan-arrival="Immunogenomics"><a href="#Immunogenomics">Immunogenomics</a></li>
    <li data-magellan-arrival="Personalized_neoantigen_vaccine_clinical_trials"><a href="#Personalized_neoantigen_vaccine_clinical_trials">Vaccine trials</a></li>
    <li data-magellan-arrival="Targeted_therapy_clinical_trials"><a href="#Targeted_therapy_clinical_trials">Targeted therapy trials</a></li>
    <li data-magellan-arrival="Variant_interpretation"><a href="#Variant_interpretation">Variant interpretation</a></li>
    <li data-magellan-arrival="Precision_medicine"><a href="#Precision_medicine">Precision medicine</a></li>
    <li data-magellan-arrival="AI_and_machine_learning"><a href="#AI_and_machine_learning">AI/ML</a></li>
  </ul>
</div>

<h2 data-magellan-destination="Overview">Overview</h2>
<a name="Overview"></a>

The Griffith lab is a combined research group driven by the interests of twin scientists [Malachi Griffith](http://malachigriffith.org/) and [Obi Griffith](http://obigriffith.org/). The focus of the lab is on developing methods of applied bioinformatics for personalized medicine and improved cancer care.

Our research is committed to developing open-access and open-source resources for cancer genome analysis. Research projects cover a wide spectrum of cancer informatics and clinical statistics with an emphasis on translation and application. Specifically, we use computational methods for the analysis of large cancer datasets at the molecular level (DNA, RNA, and protein) to identify markers for diagnosis, prognosis, and drug response prediction in cancer. We have contributed to the early development of methods for the analysis of transcriptional regulation (ORegAnno) and RNA-seq analysis and visualization (ALEXA-seq Platform).

The group is engaged in a large number of tumor sequencing projects for breast, lymphoma, glioblastoma, lung, and other cancers, investigating primary, relapse, and drug-resistant tumors. To this end, we have worked with others at the [McDonnell Genome Institute](http://genome.wustl.edu/) to develop end-to-end pipelines for clinical cancer sequencing that automate state-of-the-art methods for sequence alignment, somatic variation detection, RNA sequence analysis, and the integration of these data types into user-friendly reports of the most clinically relevant genome and transcriptome changes in a tumor or cohort of tumors ([Genome Modeling System](https://github.com/genome/gms/wiki)). To aid in this effort our group has developed software, databases, knowledgebases, and web tools for interrogation of the druggable genome ([DGIdb](http://dgidb.org/)), identification of cancer driver mutations ([DoCM](http://docm.info/)), interpretation of clinically actionable variants in cancer ([CIViC](http://civicdb.org)), and genomic visualization ([GenVisR](https://bioconductor.org/packages/release/bioc/html/GenVisR.html)). We are also working with organizations such as the Global Alliance for Genomics Health (GA4GH) and ClinGen to help define data models and standards for clinical translation of genomics data, in particular through our leadership of the driver project: [Variant Interpretation for Cancer Consortium](http://cancervariants.org).

Immunogenomics has become a major focus of the lab. We develop tools for the identification and prioritization of tumor neoantigens ([pVACtools](http://pvactools.org)) and apply them to the design of personalized neoantigen vaccines, several of which have now been evaluated in clinical trials. We are also extending our genomic and immunogenomic approaches to spontaneous cancers in companion animals as models of human disease, and integrating our knowledgebases with large language models and other AI methods to make curated cancer knowledge easier to access and apply.

In addition to our basic and clinical research interests, we are also passionate about the scholarship of teaching and learning. We have made substantial contributions to the training and education of tomorrow's bioinformaticians through our involvement in [CBW](https://bioinformatics.ca/), [CSHL](https://meetings.cshl.edu/courses.aspx?course=C-SEQTEC) workshops and the [BioStars](https://www.biostars.org/) forum. We have developed online courses for [RNA sequence analysis](http://rnabio.org), [Genomic Visualization in R](http://genviz.org), and [precision/personalized medicine bioinformatics](http://pmbio.org).

<h2 data-magellan-destination="Breast_cancer_genomics">Breast cancer genomics</h2>
<a name="Breast_cancer_genomics"></a>

{% include project
  title="Personalized ctDNA micro-panels to monitor and predict outcomes in triple-negative breast cancer"

  description="Circulating tumor DNA (ctDNA) can be used to track disease and predict therapeutic response, but most approaches rely on large panels of genes commonly mutated across all breast cancers. We assessed whether small, patient-specific micro-panels could be used instead for patients with triple-negative breast cancer (TNBC). Tumor/normal exome sequencing at diagnosis was used to design custom panels of 4-6 somatic variants for each of 50 patients, and variant allele fractions in peripheral blood were tracked from baseline through surgery and up to 48 months of follow-up. For patients who relapsed and had blood drawn within 6 months of relapse, the micro-panels detected molecular relapse an average of 4.3 months before clinical relapse, and molecular relapse was more common in patients who did not achieve a pathological complete response. These results show that inexpensive personalized ctDNA micro-panels can sensitively monitor remission and may enable earlier intervention."

  team="Erica Barnell, Bryan Fisk, Zachary Skidmore, Kelsy Cotto, Anamika Basu, Miller Richters"

  citation="Barnell et al. 2022. Personalized ctDNA micro-panels can monitor and predict clinical outcomes for patients with triple-negative breast cancer. Scientific Reports. 12(1):17732."

  pmid="36273232"

  image="/assets/img/research/ctDNA_micropanel_overview.jpg"
%}

{% include project
  title="The prognostic effects of somatic mutations in ER-positive breast cancer"

  description="Outcomes for patients with estrogen receptor-positive (ER+) breast cancer are highly variable. To determine how somatic mutations interact with prognosis, we performed targeted sequencing of 83 genes in primary tumors from 625 postmenopausal (UBC-TAM series) and 328 premenopausal (MA12 trial) hormone receptor-positive patients, with independent validation in the METABRIC study. We confirmed known associations of MAP3K1 and PIK3CA mutations with luminal A status and favorable prognosis, and of TP53 mutations with luminal B/non-luminal tumors and poor prognosis. We also identified NF1 frame-shift/nonsense mutations as a validated driver of poor outcome, a reproducible poor-outcome association for PIK3R1 mutations in premenopausal patients, and a strong association between DDR1 mutations and poor prognosis. These findings suggest that uncommon recurrent somatic mutations contribute to the variable outcomes that typify ER+ breast cancer."

  team="Nick Spies, Jason Kunisaki, Kilannin Krysiak, Jasreet Hundal, Ben Ainscough, Zachary Skidmore, Katie Campbell, Shaopeng Liu"

  citation="Griffith et al. 2018. The prognostic effects of somatic mutations in ER-positive breast cancer. Nature Communications. 9(1):3476."

  pmid="30181556"

  image="/assets/img/research/ERpos_prognostic_mutations.jpg"

  image_width="600"
%}

<h2 data-magellan-destination="Liver_cancer_genomics">Liver cancer genomics</h2>
<a name="Liver_cancer_genomics"></a>

{% include project
  title="Genomic and transcriptomic alterations of hepatocellular carcinoma in non-cirrhotic livers"

  description="Hepatocellular carcinoma (HCC) typically arises from chronic liver inflammation and cirrhosis, but a subset of cases develop in non-cirrhotic livers. To characterize this disease, we performed whole genome and transcriptome sequencing of 30 surgically resected tumors, primarily non-cirrhotic HCC, with adjacent normal tissue, and used the somatic variants discovered to design capture reagents for an additional 87 cirrhotic and non-cirrhotic cases. We identified recurrent TERT promoter mutations in more than half of non-cirrhotic discovery samples, frequent TP53, CTNNB1, and APOB mutations, downregulation of cytochrome P450-mediated metabolism, and novel NR1H4 fusions. The comparable mutational landscapes of cirrhotic and non-cirrhotic HCC support a convergence at the genomic level during disease progression, suggesting that genomics-based treatments may apply to both subtypes."

  team="Zachary Skidmore, Jason Kunisaki, Kelsy Cotto, Erica Barnell, Jasreet Hundal, Kilannin Krysiak, Lee Trani, Jason Walker"

  citation="Skidmore et al. 2022. Genomic and transcriptomic somatic alterations of hepatocellular carcinoma in non-cirrhotic livers. Cancer Genetics. 264-265:90-99."

  pmid="35568002"

  image="/assets/img/research/noncirrhotic_HCC_landscape.jpg"
%}

{% include project
  title="A genomic case study of mixed fibrolamellar hepatocellular carcinoma"

  description="We reported the first comprehensive genomic analysis of a case of Mixed fibrolamellar hepatocellular carcinoma (mFL-HCC). No common HCC-associated mutations were identified. The very low mutation rate of this case, large number of mostly single-copy, long-range copy number variants, and high expression of ERBB2 were more consistent with previous reports of pure FL-HCC than conventional HCC. In particular, the DNAJB1:PRKACA fusion transcript specifically associated with pure FL-HCC was detected at very high expression levels. Subsequent analysis revealed the presence of this fusion in all primary and metastatic samples, including those with mixed or conventional HCC pathology. A second case of mFL-HCC confirmed our finding that the fusion was detectable in conventional components. An expanded screen identified a third case of fusion-positive HCC, which upon review, also had both conventional and fibrolamellar features. This screen confirmed the absence of the fusion in all conventional HCC and adjacent non-tumor liver samples. These results indicate that mFL-HCC is similar to pure FL-HCC at the genomic level and the DNAJB1:PRKACA fusion can be used as a diagnostic tool for both pure and mFL-HCC."

  team="Kilannin Krysiak, Avinash Ramu, Zachary Skidmore, Jason Kunisaki"

  image="/assets/img/research/HCC32_combined.png"

  citation="Griffith, Griffith, Krysiak et al. 2016. Annals of Oncology. 27(6):1148-54."

  pmid="27029710"
%}

<h2 data-magellan-destination="Lung_cancer_genomics">Lung cancer genomics</h2>
<a name="Lung_cancer_genomics"></a>

{% include project
  title="Genomic and transcriptomic features of relapsed small cell lung cancer"

  description="Relapsed small cell lung cancer (SCLC) is characterized by treatment resistance and poor outcomes, but its molecular landscape has not been well described. Building on our earlier study of WNT pathway alterations, we analyzed 54 relapsed and 27 treatment-naive SCLC samples (including 26 patient-matched pairs) by whole-exome sequencing, with subsets also analyzed by whole-genome and RNA sequencing. Relapsed tumors carried mutational signatures of platinum and APOBEC mutagenesis and were characterized by MYC, MYCL, and MYCN amplifications. Both treatment-naive and relapsed tumors had high numbers of predicted mutation-associated neoantigens, and relapse samples showed potential mechanisms of immune evasion including CD24 amplification, IDO1 overexpression, increased M2 macrophages, and HLA-E upregulation. Alternative splicing also differed between diagnosis and relapse, affecting genes involved in DNA repair, metabolism, and the WNT and MYC pathways, pointing to splicing machinery, WNT signaling, and immune evasion as potential therapeutic vulnerabilities."

  team="My Hoang, Zachary Skidmore, Joshua McMichael"

  citation="Devarakonda et al. 2026. Genomic and transcriptomic features of relapsed SCLC. Journal of Thoracic Oncology. 104201."

  pmid="42749049"
%}

{% include project
  title="Recurrent WNT Pathway Alterations are Frequent in Relapsed Small Cell Lung Cancer"

  description="Nearly all patients with small cell lung cancer (SCLC) eventually relapse with chemotherapy-resistant disease. The molecular mechanisms driving chemotherapy resistance in SCLC remain to be characterized. We performed whole-exome sequencing of paired SCLC tumor samples procured at diagnosis (treatment-naive samples) and relapse (relapse samples) from 12 patients, along with unpaired relapse samples obtained from 18 additional patients. We observed multiple somatic copy number alterations, including gains in ABCC1, and deletions in MYCL, MSH2, and MSH6 among relapse samples. Relapse samples also showed recurrent mutations in regulators of WNT signaling, such as CHD8 and APC. Analysis of RNA-sequencing data suggested enrichment for “ASCL1-low” expression subtype and WNT activation in relapse samples. Activation of WNT signaling in chemotherapy-sensitive human SCLC cell lines through APC knockdown induced chemotherapy resistance. Additionally, in vitro-derived chemotherapy-resistant cell lines demonstrated increased WNT activity. Our results support a role for WNT signaling activation as a mechanism of chemotherapy resistance in relapsed SCLC."

  team="Alex Wagner, Zach Skidmore, Kilannin Krysiak, Avinash Ramu, Lee Trani, Jason Kunisaki, Nick Spies"

  image="/assets/img/research/SCLC_figure_1b.png"

  citation="Wagner, Devarakonda, et al. Recurrent WNT pathway alterations are frequent in relapsed small cell lung cancer. Nat Commun. 2018 Sep 17;9(1):3787."
  
  pmid="30224629"

%}

<h2 data-magellan-destination="Lymphoma_genomics">Lymphoma genomics</h2>
<a name="Lymphoma_genomics"></a>

{% include project
  title="Ultra-deep sequencing reveals the mutational landscape of classical Hodgkin lymphoma"

  description="The malignant Hodgkin and Reed-Sternberg (HRS) cells of classical Hodgkin lymphoma (cHL) are scarce within affected lymph nodes, making driver mutations difficult to detect. Rather than purifying these rare cells, we exome sequenced 31 cHL tumor/normal pairs to approximately 1,000x median depth, and verified more than 95% of discovered mutations with an orthogonal error-corrected sequencing approach. We identified mutations in genes not previously associated with cHL, including CDH5 and PCDH7, novel stop-gain mutations in IL4R, and a recurrent pattern of mutations in pathways regulating Hippo signaling. We also demonstrated the first application of single-nuclei RNA sequencing in cHL, identifying a putative cluster of HRS cells carrying a somatic variant from our exome data. In a follow-up study of composite lymphomas, in which classical Hodgkin and non-Hodgkin lymphoma occur in the same patient, shared somatic mutations (including TNFRSF14 stop-gain mutations) and common B-cell receptor clonotypes pointed to a common founding precursor."

  team="Felicia Gomez, Bryan Fisk, Joshua McMichael, Matthew Mosior, Zachary Skidmore, Kilannin Krysiak, Cody Ramirez, Matthew Matlock, Alina Schmidt, Lee Trani, Jason Walker"

  citation="Gomez et al. 2026. Exome sequencing of Hodgkin and non-Hodgkin composite lymphomas identifies shared somatic mutations indicative of common founding precursors. Cancer Genetics. 304-305:12-20."

  pmid="41791303"

  citation2="Gomez et al. 2023. Ultra-Deep Sequencing Reveals the Mutational Landscape of Classical Hodgkin Lymphoma. Cancer Research Communications. 3(11):2312-2330."

  pmid2="37910143"

  image="/assets/img/research/Hodgkin_mutational_landscape.jpg"
%}

{% include project
  title="Recurrent somatic mutations affecting B-cell receptor signaling pathway genes in follicular lymphoma"

  description="Follicular lymphoma (FL) is the most common form of indolent non-Hodgkin lymphoma, yet it remains only partially characterized at the genomic level. To improve our understanding of the genetic underpinnings of this incurable and clinically heterogeneous disease, whole-exome sequencing was performed on tumor/normal pairs from a discovery cohort of 24 patients with FL. Using these data and mutations identified in other B-cell malignancies, 1716 genes were sequenced in 113 FL tumor samples from 105 primarily treatment-naive individuals. We identified 39 genes that were mutated significantly above background mutation rates. CREBBP mutations were associated with inferior PFS. In contrast, mutations in previously unreported HVCN1, a voltage-gated proton channel-encoding gene and B-cell receptor signaling modulator, were associated with improved PFS. In total, 47 (44.8%) patients harbor mutations in the interconnected B-cell receptor (BCR) and CXCR4 signaling pathways. Histone gene mutations were more frequent than previously reported (identified in 43.8% of patients) and often co-occurred (17.1% of patients). A novel, recurrent hotspot was identified at a posttranslationally modified residue in the histone H2B family. This study expands the number of mutated genes described in several known signaling pathways and complexes involved in lymphoma pathogenesis (BCR, Notch, SWitch/sucrose nonfermentable (SWI/SNF), vacuolar ATPases) and identified novel recurrent mutations (EGR1/2, POU2AF1, BTK, ZNF608, HVCN1) that require further investigation in the context of FL biology, prognosis, and treatment. In a follow-up clinicogenomic analysis of 370 patients from Alliance trials and real-world cohorts, we defined a mutations associated with progression (MAP) signature based on 7 genes (STAT6, TP53, IGLL5, B2M, SOCS1, MYD88, and CREBBP) that identifies newly diagnosed FL patients with shorter progression-free survival."

  team="Kilannin Krysiak, Felicia Gomez, Cody Ramirez, Matthew Mosior, Zachary Skidmore, Matthew Matlock, Lee Trani"

  image="/assets/img/research/FL_Histone_CoOccurence.png"

  citation="Russler-Germain et al. 2023. Mutations associated with progression in follicular lymphoma predict inferior outcomes at diagnosis: Alliance A151303. Blood Advances. 7(18):5524-5539."

  pmid="37493986"

  citation2="Krysiak et al. 2017. Recurrent somatic mutations affecting B-cell receptor signaling pathway genes in follicular lymphoma. Blood. 129(4):473-483."

  pmid2="28064239"
%}

<h2 data-magellan-destination="Head_and_neck_cancer_genomics">Head and neck cancer genomics</h2>
<a name="Head_and_neck_cancer_genomics"></a>

{% include project
  title="Oral cavity squamous cell carcinoma xenografts"

  description="Comprehensive genomic analysis was performed on patient derived xenografts for oral squamous cell carcinomas (OSCC). We found PDX samples were largely correlative with the primary tumors from which they were derived. PDX models were able to retain the heterogeneous mutational landscape and clonal architecture of tumors. Somatic differences between the PDX and corresponding OSCC primary samples consisted primarily of low-frequency mutations, making these xenografts ideal models for exploring OSCC tumor biology."

  team="Katie Campbell, Zachary Skidmore, Erica Barnell"

  image="/assets/img/research/oscc_pdx_graphical_abstract.png"

  citation="Campbell, Lin T, Zolkind P, et al. Oral Cavity Squamous Cell Carcinoma Xenografts Retain Complex Genotypes and Intertumor Molecular Heterogeneity. Cell Rep. 2018 Aug 21;24(8):2167-2178."

  pmid="30134176"

%}

<h2 data-magellan-destination="Cancer_models">Cancer models</h2>
<a name="Cancer_models"></a>

{% include project
  title="Genomics of feline oral squamous cell carcinoma as a model of human head and neck cancer"

  description="Feline oral squamous cell carcinoma (FOSCC) is the most common oral cancer in cats and has been proposed as a spontaneous model of human head and neck squamous cell carcinoma (HNSCC) because of its similar biology, treatment course, and outcome. In collaboration with veterinary oncologists, we adapted the McDonnell Genome Institute's cancer genomics pipelines (the Genome Modeling System) to the feline genome. An initial exome and transcriptome study of six cats identified somatic mutations in TP53, KAT2B, and ARID1A and gene expression changes resembling human oral SCC, and a virome sequencing study found no consistent viral cause. In a larger exome study of 36 tumors, TP53 was mutated in 71% of cases and recurrent copy number changes affected CDKN2A, PTEN, and MYC. Despite a very low tumor mutational burden, the genomic landscape of FOSCC parallels HPV-negative HNSCC."

  team="Zachary Skidmore, Bryan Fisk"

  citation="Chu et al. 2026. Whole Exome Sequencing of Feline Oral Squamous Cell Carcinoma Reveals Genomic Parallels With Human Head and Neck Squamous Cell Carcinoma. Veterinary and Comparative Oncology. 24(2):300-312."

  pmid="41725028"

  citation2="Rodney et al. 2023. Genomic landscape and gene expression profiles of feline oral squamous cell carcinoma. Frontiers in Veterinary Science. 10:1079019."

  pmid2="37266381"

  citation3="Chu et al. 2020. A virome sequencing approach to feline oral squamous cell carcinoma to evaluate viral causative factors. Veterinary Microbiology. 240:108491."

  pmid3="31902496"

  image="/assets/img/research/FOSCC_vs_HNSCC_pathways.jpg"
%}

{% include project
  title="Single-cell T-cell receptor repertoire profiling in dogs"

  description="Spontaneous cancers in companion dogs are robust models of human disease, but tracking tumor-specific immune responses in these models requires species-specific reagents for single-cell T-cell receptor sequencing (scTCRseq). We developed and demonstrated dog-specific scTCRseq integrated with single-cell RNA sequencing using peripheral blood or lymph node samples from five healthy dogs, two dogs with T-cell lymphoma, and four dogs with melanoma. Across 77,809 V(D)J-expressing cells we observed nearly all known functional TCR alpha and beta gene segments, and found evidence supporting re-annotation of several segments previously considered pseudogenes. Healthy dogs had highly diverse repertoires, T-cell lymphomas had clonal repertoires, and vaccine-treated melanoma dogs were dominated by a few highly abundant clonotypes, predominantly activated CD8+ T cells that may represent anti-tumor T-cell populations. This approach enables immune monitoring in canine cancer immunotherapy studies."

  team="My Hoang, Zachary Skidmore, Bryan Fisk"

  citation="Hoang et al. 2024. Single-cell T-cell receptor repertoire profiling in dogs. Communications Biology. 7(1):484."

  pmid="38649520"

  image="/assets/img/research/dog_TCR_enrichment.jpg"
%}

{% include project
  title="Endothelial cells are a key target of IFN-gamma during immune checkpoint blockade in a mouse model of bladder cancer"

  description="To explore mechanisms of response to combined PD-1/CTLA-4 immune checkpoint blockade (ICB) in individual cell types, we generated single-cell RNA sequencing data from a mouse model of invasive urothelial carcinoma under three conditions: untreated tumors, treated tumors, and tumors treated after CD4+ T-cell depletion. Tumor cells were identified by detection of somatic variants and other cell types were classified computationally. Gene set enrichment analysis revealed that endothelial cells were enriched for upregulated IFN-gamma response genes in treated tumors, and functional experiments showed that knocking out IFN-gamma receptor 1 in endothelial cells inhibited treatment response. These results indicate that IFN-gamma signaling in endothelial cells is a key mediator of ICB-induced anti-tumor activity."

  team="Sharon Freshour, Bryan Fisk, Matthew Mosior, Zachary Skidmore"

  citation="Freshour et al. 2023. Endothelial cells are a key target of IFN-g during response to combined PD-1/CTLA-4 ICB treatment in a mouse model of bladder cancer. iScience. 26(10):107937."

  pmid="37810214"

  image="/assets/img/research/bladder_ICB_IFNg_graphical_abstract.jpg"
%}

{% include project
  title="Genomic landscape of canine appendicular osteosarcoma"

  description="Osteosarcoma is rare in children but is one of the most common cancers in adult large-breed dogs. We adapted an automated whole genome, exome, and RNA sequencing pipeline for use in dogs and comprehensively evaluated both the primary and pulmonary metastatic tumors from two dogs with appendicular osteosarcoma. Chromosomal lesions were the most common type of mutation, and copy-number-neutral loss of heterozygosity of mutant TP53 was the most significant driver event. The mutational landscape varied substantially between dogs but was similar within each patient. As in human osteosarcoma, canine tumors were characterized by loss of cell cycle checkpoint integrity and DNA damage response pathways, supporting mutational profiling of individual patients prior to targeted therapy."

  team="Zachary Skidmore, Jason Kunisaki, Jason Walker"

  citation="Chu et al. 2021. Unraveling the chaotic genomic landscape of primary and metastatic canine appendicular osteosarcoma with current sequencing technologies and bioinformatic approaches. PLoS One. 16(2):e0246443."

  pmid="33556121"
%}

{% include project
  title="A spontaneous aggressive ER+ mammary tumor model driven by Kras activation"

  description="The NRL-PRL mouse model, defined by mammary-selective expression of transgenic rat prolactin, develops spontaneous ER+ mammary tumors, mimicking the association between elevated prolactin and risk of ER+ breast cancer in postmenopausal women. Whole-genome and exome sequencing of end-stage tumors revealed canonical activating mutations and copy number amplifications of Kras, and activating Ras alterations were confirmed in 79% of tumors in an extension cohort. Transcriptome analyses across the course of tumorigenesis revealed marked Ras-associated changes in established tumors compared with preneoplastic tissue, affecting mitosis, cell adhesion, invasion, and the surrounding tumor environment. These analyses suggest that prolactin creates a selective bottleneck for spontaneous Ras-driven tumors that may model a subset of aggressive clinical ER+ breast cancers."

  team="Katie Campbell, Erica Barnell, Zachary Skidmore, Kilannin Krysiak"

  citation="Campbell et al. 2019. A Spontaneous Aggressive ERα+ Mammary Tumor Model Is Driven by Kras Activation. Cell Reports. 28(6):1526-1537.e4."

  pmid="31390566"

  image="/assets/img/research/Kras_ER_mammary_model.jpg"
%}

{% include project
  title="Genomic analysis of the Stat1-/- mouse model of ER+ breast cancer"

  description="ER+ luminal tumors are the most frequent subtype of breast cancer. Stat1−/− mice develop mammary tumors that closely resemble this cancer subtype. To identify transforming events that contribute to tumorigenesis, we performed whole genome sequencing of Stat1−/− primary mammary tumors and matched normal tissues. This investigation identified somatic truncating mutations affecting the prolactin receptor (Prlr) in all tumor samples. Targeted sequencing confirmed the presence of these mutations in precancerous lesions, indicating this is an early event in tumorigenesis. Functional evaluation showed that co-expression of truncated and wild-type Prlr led to aberrant Stat3 and Stat5 activation downstream of the receptor, cellular transformation in vitro and tumor formation in vivo."

  team="Kilannin Krysiak, Zachary Skidmore, Jasreet Hundal, Lee Trani"

  image="/assets/img/research/Stat1_slider_image.png"

  citation="Griffith, Chan et al. 2016. Cell Reports. 17(1):249-60."

  pmid="27681435"
%}

<h2 data-magellan-destination="Immunogenomics">Immunogenomics</h2>
<a name="Immunogenomics"></a>

{% include project
  title="Neoantigen characterization and personalized cancer vaccine design"

  description="In support of numerous clinical trials, we create and apply immunogenomics tools to help predict response to checkpoint blockade therapies and design personalized cancer vaccines. Our pVACtools suite provides an end-to-end solution for neoantigen characterization: identifying altered peptides arising from point mutations, insertions and deletions, gene fusions, and splicing alterations; predicting peptide:MHC binding with an ensemble of class I and II algorithms; prioritizing candidates using expression, clonality, and other features; and supporting the design of DNA, mRNA, and synthetic long peptide vaccines. We have shown that accounting for proximal (nearby) germline and somatic variants improves neoantigen prediction, and developed pVACview, an interactive tool that lets researchers and clinicians efficiently review, prioritize, and select neoantigen candidates. The latest release, pVACtools v6, adds peptide presentation and immunogenicity scoring, reference proteome similarity checks, new tools for splicing-derived and noncanonical neoantigens, improved vector vaccine design, and support for many non-human species."

  team="Susanna Kiwala, My Hoang, Huiming Xia, Evelyn Schmidt, Miller Richters, Luke Hendrickson, Kelsy Cotto, Zachary Skidmore, Kartik Singhal, Jennie Yao, Mariam Khanfar, Isabel Risch, Joshua McMichael, Jasreet Hundal, Katie Campbell, Yang-Yang Feng, Connor Liu, Aaron Graubert, Amber Wollam, Jason Walker"

  image="/assets/img/research/immunogenomics.png"

  citation="Hoang et al. 2026. pVACtools v6: A comprehensive suite for neoantigen prediction, visualization, and therapy design. arXiv:2606.26659."

  pmid="42396206"

  citation2="Xia et al. 2024. pVACview: an interactive visualization tool for efficient neoantigen prioritization and selection. Genome Medicine. 16(1):132."

  pmid2="39538339"

  citation3="Hundal, Kiwala et al. 2020. pVACtools: A Computational Toolkit to Identify and Visualize Cancer Neoantigens. Cancer Immunology Research. 8(3):409-420."

  pmid3="31907209"

  citation4="Hundal et al. 2019. Accounting for proximal variants improves neoantigen prediction. Nature Genetics. 51(1):175-179."

  pmid4="30510237"

  citation5="Hundal et al. 2016. pVAC-Seq: A genome-guided in silico approach to identifying tumor neoantigens. Genome Medicine. 8(1):11."

  pmid5="26825632"
%}

{% include project
  title="Computational prediction of MHC anchor locations guides neoantigen identification and prioritization"

  description="Most neoantigens arise from single-nucleotide variants, so differences between mutant and wild-type peptides are subtle. A potentially underappreciated factor in neoantigen prediction is where the mutation falls relative to the anchor positions that bind the peptide to a patient's specific MHC molecules: some positions are presented to the T-cell receptor for recognition while others anchor the peptide to the MHC. We computationally predicted anchor positions for different peptide lengths across 328 common HLA alleles and identified distinct anchoring patterns among them. Analysis of 923 tumor samples showed that 6 to 38% of neoantigen candidates are potentially misclassified and can be rescued using allele-specific anchor knowledge. Anchor predictions were supported by protein crystallography structures and experimentally validated with peptide-MHC stability and competition binding assays, and have been incorporated into pVACtools to improve neoantigen selection for clinical studies."

  team="Huiming Xia, Joshua McMichael, Miller Richters, Anamika Basu, Cody Ramirez, Kelsy Cotto, Sharon Freshour, Jasreet Hundal, Susanna Kiwala"

  citation="Xia, McMichael et al. 2023. Computational prediction of MHC anchor locations guides neoantigen identification and prioritization. Science Immunology. 8(82):eabg2200."

  pmid="37027480"

  image="/assets/img/research/MHC_anchor_scenarios.jpg"
%}

{% include project
  title="Genomic and immunologic diversity of malignant brain tumors through multisector analysis"

  description="Targeted and immune-based therapies have shown limited efficacy against primary brain malignancies such as glioblastoma, and intratumoral heterogeneity is implicated in treatment resistance. To understand whether this diversity is also present in brain metastases, and how it shapes the local immune microenvironment, we profiled 93 spatially distinct regions from 30 malignant brain tumors using whole-exome, RNA, and T-cell receptor sequencing. Gliomas showed significantly greater spatial heterogeneity of genomic alterations and neoantigens than brain metastases, and this diversity was mirrored in the distribution of T-cell clones, with some gliomas harboring highly expanded but spatially restricted clonotypes. These results highlight the importance of multisector analysis for the design of targeted and immune-based therapies, including neoantigen vaccines, against intracranial malignancies."

  team="Miller Richters, Zachary Skidmore, Bryan Fisk"

  citation="Schaettler et al. 2022. Characterization of the Genomic and Immunologic Diversity of Malignant Brain Tumors through Multisector Analysis. Cancer Discovery. 12(1):154-171."

  pmid="34610950"

  image="/assets/img/research/brain_tumor_multisector.jpg"
%}

<h2 data-magellan-destination="Personalized_neoantigen_vaccine_clinical_trials">Personalized neoantigen vaccine clinical trials</h2>
<a name="Personalized_neoantigen_vaccine_clinical_trials"></a>

[//]: # (Note that this section is not formatted the same as other projects above and below)

As part of our interest in precision medicine and cancer genomics, we have been and are currently involved with several clinical trials at Washington University School of Medicine in which personalized cancer vaccines were designed using patient-specific neoantigens identified with our pVACtools software. All involve personalized cancer vaccines either alone or in combination with other therapies (most commonly checkpoint blockade therapy). Several of these trials have now completed and reported their results, showing that personalized neoantigen vaccines are safe, feasible, and induce neoantigen-specific T-cell responses in patients with triple-negative breast cancer, glioblastoma, pancreatic cancer, and follicular lymphoma. Publications are linked below for trials that have reported results; the remaining trials are ongoing or awaiting publication.

#### Kidney Cancer (Renal Cell Carcinoma)

PolyImmune {Durvalumab (MEDI4736) and Tremelimumab} & Vaccine Orchestrated Treatment for Patients With Advanced/Metastatic Renal Cell Carcinoma [(NCT03598816)](https://clinicaltrials.gov/ct2/show/NCT03598816)

#### Lung Cancer

A Personal Cancer Vaccine (NEO-PV-01) With Pembrolizumab and Chemotherapy for Patients With Lung Cancer [(NCT03380871)](https://clinicaltrials.gov/ct2/show/NCT03380871)

Personalized Neoantigen Vaccine in Combination With Durvalumab (MEDI4736) in Extensive Stage Small Cell Lung Cancer [(NCT04397003)](https://clinicaltrials.gov/ct2/show/NCT04397003)

#### Brain Cancer

Neoantigen-based Personalized DNA Vaccine in Patients With Newly Diagnosed, Unmethylated Glioblastoma [(NCT04015700)](https://clinicaltrials.gov/ct2/show/NCT04015700) PMID: [42120910](https://pubmed.ncbi.nlm.nih.gov/42120910/)

Neoantigen-based Personalized Vaccine Combined With Immune Checkpoint Blockade Therapy in Patients With Newly Diagnosed, Unmethylated Glioblastoma [(NCT03422094)](https://clinicaltrials.gov/ct2/show/NCT03422094)

Neoepitope-based Personalized DNA Vaccine Approach in Pediatric Patients With Recurrent Brain Tumors [(NCT03988283)](https://clinicaltrials.gov/ct2/show/NCT03988283)

#### Breast Cancer

Safety and Immunogenicity of a Personalized Polyepitope DNA Vaccine Strategy in Breast Cancer Patients With Persistent Triple-Negative Disease Following Neoadjuvant Chemotherapy [(NCT02348320)](https://clinicaltrials.gov/ct2/show/NCT02348320) PMID: [39538331](https://pubmed.ncbi.nlm.nih.gov/39538331/)

Neoantigen DNA Vaccine Alone vs. Neoantigen DNA Vaccine Plus Durvalumab in Triple Negative Breast Cancer Patients Following Standard of Care Therapy [(NCT03199040)](https://clinicaltrials.gov/ct2/show/NCT03199040)

#### Pancreatic Cancer

Neoantigen DNA Vaccine in Pancreatic Cancer Patients Following Surgical Resection and Adjuvant Chemotherapy [(NCT03122106)](https://clinicaltrials.gov/ct2/show/NCT03122106) PMID: [42696575](https://pubmed.ncbi.nlm.nih.gov/42696575/)

Neoantigen Peptide Vaccine Strategy in Pancreatic Cancer Patients Following Surgical Resection and Adjuvant Chemotherapy [(NCT03956056)](https://clinicaltrials.gov/ct2/show/NCT03956056) PMID: [42696575](https://pubmed.ncbi.nlm.nih.gov/42696575/)

Neoantigen Vaccines in Pancreatic Cancer in the Window Prior to Surgery [(NCT05111353)](https://clinicaltrials.gov/ct2/show/NCT05111353)

#### Follicular Lymphoma

Personalized Tumor Vaccine Strategy and PD-1 Blockade in Patients With Follicular Lymphoma [(NCT03121677)](https://clinicaltrials.gov/ct2/show/NCT03121677) PMID: [38713894](https://pubmed.ncbi.nlm.nih.gov/38713894/)

#### Prostate Cancer

Neoantigen DNA Vaccine in Combination With Nivolumab/Ipilimumab and PROSTVAC in Metastatic Hormone-Sensitive Prostate Cancer [(NCT03532217)](https://clinicaltrials.gov/ct2/show/NCT03532217)

#### Melanoma (collaboration with UPenn/PICI)

Dendritic Cell Vaccination in Patients With Advanced Melanoma [(NCT03092453)](https://clinicaltrials.gov/ct2/show/NCT03092453)

#### Colorectal Cancer (collab with UPenn/PICI)

DC Vaccine in Colorectal Cancer [(NCT03730948)](https://clinicaltrials.gov/ct2/show/NCT03730948)

<h2 data-magellan-destination="Targeted_therapy_clinical_trials">Targeted therapy clinical trials</h2>
<a name="Targeted_therapy_clinical_trials"></a>

[//]: # (Note that this section is not formatted the same as other projects above and below)

#### Breast Cancer

Personalized ctDNA micro-panels can monitor and predict clinical outcomes for patients with triple-negative breast cancer [(NCT02124902)](https://clinicaltrials.gov/ct2/show/NCT02124902) PMID: [36273232](https://pubmed.ncbi.nlm.nih.gov/36273232/)

Immunogenomic profiling and pathological response results from a clinical trial of docetaxel and carboplatin in triple-negative breast cancer [(NCT02124902)](https://clinicaltrials.gov/ct2/show/NCT02124902) & [(NCT02547987)](https://clinicaltrials.gov/ct2/show/NCT02547987) PMID: [34173924](https://pubmed.ncbi.nlm.nih.gov/34173924/)

A Phase II Trial of Neoadjuvant MK-2206, an AKT Inhibitor, with Anastrozole in Clinical Stage II or III PIK3CA-Mutant ER-Positive and HER2-Negative Breast Cancer [(NCT01776008)](https://clinicaltrials.gov/ct2/show/NCT01776008) PMID: [28874413](https://pubmed.ncbi.nlm.nih.gov/28874413/)

NeoPalAna: Neoadjuvant Palbociclib, a Cyclin-Dependent Kinase 4/6 Inhibitor, and Anastrozole for Clinical Stage 2 or 3 Estrogen Receptor-Positive Breast Cancer [(NCT01723774)](https://clinicaltrials.gov/ct2/show/NCT01723774) PMID: [28270497](https://pubmed.ncbi.nlm.nih.gov/28270497/)

Genomic characterization of HER2-positive breast cancer and response to neoadjuvant trastuzumab and chemotherapy-results from the ACOSOG Z1041 (Alliance) trial. [(NCT00513292)](https://clinicaltrials.gov/ct2/show/NCT00513292) PMID: [28453704](https://pubmed.ncbi.nlm.nih.gov/28453704/)

A Phase I Trial of BKM120 (Buparlisib) in Combination with Fulvestrant in Postmenopausal Women with Estrogen Receptor-Positive Metastatic Breast Cancer [(NCT01339442)](https://clinicaltrials.gov/ct2/show/NCT01339442) PMID: [26563128](https://pubmed.ncbi.nlm.nih.gov/26563128/)

#### Brain Cancer

NT-I7, a Long-Acting Interleukin 7, Increases Lymphocyte Counts and Induces CD8+ T-cell Clonotype Expansion in Patients with Newly Diagnosed High-Grade Gliomas [(NCT03687957)](https://clinicaltrials.gov/ct2/show/NCT03687957) PMID: [41880597](https://pubmed.ncbi.nlm.nih.gov/41880597/)

#### Lymphoma

Phase 1/dose expansion trial of brentuximab vedotin and lenalidomide in relapsed or refractory diffuse large B-cell lymphoma [(NCT02086604)](https://clinicaltrials.gov/ct2/show/NCT02086604) PMID: [34780623](https://pubmed.ncbi.nlm.nih.gov/34780623/)

Phase I Trial of N-803, an IL15 Receptor Agonist, with Rituximab in Patients with Indolent Non-Hodgkin Lymphoma [(NCT02384954)](https://clinicaltrials.gov/ct2/show/NCT02384954) PMID: [33832946](https://pubmed.ncbi.nlm.nih.gov/33832946/)

Single-Agent Ibrutinib in Relapsed or Refractory Follicular Lymphoma: A Phase 2 Consortium Trial [(NCT01849263)](https://clinicaltrials.gov/ct2/show/NCT01849263) PMID: [29074501](https://pubmed.ncbi.nlm.nih.gov/29074501/)

#### Head and Neck Cancer

Neoadjuvant and Adjuvant Pembrolizumab in Resectable Locally Advanced, Human Papillomavirus-Unrelated Head and Neck Cancer: A Multicenter, Phase 2 Trial [(NCT02296684)](https://clinicaltrials.gov/ct2/show/NCT02296684) PMID: [32665297](https://pubmed.ncbi.nlm.nih.gov/32665297/)

<h2 data-magellan-destination="Variant_interpretation">Variant interpretation</h2>
<a name="Variant_interpretation"></a>

{% include project
  title="CIViC: a community knowledgebase for expert crowdsourcing the clinical interpretation of variants in cancer"

  description="CIViC is an expert-crowdsourced knowledgebase for Clinical Interpretation of Variants in Cancer describing the therapeutic, prognostic, diagnostic and predisposing relevance of inherited and somatic variants of all types. CIViC is committed to open-source code, open-access content, public application programming interfaces (APIs) and provenance of supporting evidence to allow for the transparent creation of current and accurate variant interpretations for use in cancer precision medicine. We published a formal standard operating procedure for CIViC curation to support community-driven curation and regular submission of interpretations to ClinVar. CIViC has since grown to more than 300 contributors and serves as the curation platform for ClinGen Somatic Cancer. Recent updates added Predisposing, Oncogenic and Functional evidence types, Molecular Profiles for complex combinations of variants, new Features representing fusions, genomic regions and genome-wide biomarkers, ClinVar submission of Assertions, and guidance for the use of AI in curation. Through the Variant Interpretation for Cancer Consortium (VICC), we also harmonized CIViC with five other prominent cancer variant knowledgebases into a meta-knowledgebase of 12,856 aggregate interpretations, substantially improving the matching of patients to variant interpretations of potential clinical significance."

  team="Arpad Danos, Kilannin Krysiak, Jason Saliba, Adam Coffman, Joshua McMichael, Susanna Kiwala, Morteza Seifi, Mariam Khanfar, Lars Schimmelpfennig, Nilan Patel, Luke Hendrickson, My Hoang, Kartik Singhal, Kelsy Cotto, Zachary Skidmore, Nicholas Spies, Benjamin Ainscough, Cody Ramirez, Lynzey Kujan, Lana Sheta, Shahil Pema, Kaitlin Clark, Brian Li, Erica Barnell, Alex Wagner, Connor Liu, Rachel Bilski, Robert Lesurf, Yang Yang Feng, Lee Trani, Matt Matlock, Avinash Ramu, Katie Campbell, Greg Spies, Aaron Graubert, Amber Wollam, Jason Walker"

  image="/assets/img/research/GP-127_CIViC_simplified-overview_v2d.png"

  citation="Danos et al. 2026. CIViC 2026: expanding cancer variant curation with AI, genome-wide biomarkers, and genomic regions. Nucleic Acids Research."

  pmid="43059394"

  citation2="Krysiak et al. 2023. CIViCdb 2022: evolution of an open-access cancer variant interpretation knowledgebase. Nucleic Acids Research. 51(D1):D1230-D1241."

  pmid2="36373660"

  citation3="Krysiak et al. 2022. A community approach to the cancer-variant-interpretation bottleneck. Nature Cancer. 3(5):522-525."

  pmid3="35624339"

  citation4="Wagner et al. 2020. A harmonized meta-knowledgebase of clinical interpretations of somatic genomic variants in cancer. Nature Genetics. 52(4):448-457."

  pmid4="32246132"

  citation5="Danos et al. 2019. Standard operating procedure for curation and clinical interpretation of variants in cancer. Genome Medicine. 11(1):76."

  pmid5="31779674"

  citation6="Griffith, Spies, Krysiak et al. 2017. CIViC is a community knowledgebase for expert crowdsourcing the clinical interpretation of variants in cancer. Nature Genetics. 49(2):170–174."

  pmid6="28138153"
%}

<h2 data-magellan-destination="Precision_medicine">Precision medicine</h2>
<a name="Precision_medicine"></a>

{% include project
  title="DGIdb: mining the druggable genome"

  description="The Drug-Gene Interaction Database (DGIdb) is an open-access knowledgebase that normalizes and centralizes drug-gene interactions and gene druggability information from dozens of papers, databases, and web resources, helping clinicians and researchers generate hypotheses about how mutated genes might be targeted therapeutically or prioritized for drug development. Since its initial release in 2013, DGIdb has been substantially expanded through a series of major updates: adding sources focused on clinical trials and automated source updates (2.0); a redesigned codebase, interface, and API (3.0); integration with crowdsourced efforts such as Drug Target Commons and Wikidata (4.0); and a rebuilt architecture with a GraphQL API, modular drug and gene normalizers, and regulatory approval annotations (5.0). The 2026 release adds new interaction sources, the dgiPy and dgiR client libraries, versioned Docker images, and a public repository of current and historical data releases. DGIdb can now also be queried in natural language through large language models (see AI and machine learning below)."

  team="Susanna Kiwala, Adam Coffman, Joshua McMichael, Lars Schimmelpfennig, Kelsy Cotto, Sharon Freshour, Alex Wagner, Yang-Yang Feng, Greg Spies, Amber Wollam, Nick Spies, Ben Ainscough, Zachary Skidmore, Katie Campbell, Kilannin Krysiak, Deng Pan, Jason Walker"

  image="/assets/img/software/dgidb_screenshot.png"

  citation="Cannon et al. 2026. DGIdb in 2026: an interoperable resource for the druggable genome. Nucleic Acids Research."

  pmid="43053331"

  citation2="Cannon et al. 2024. DGIdb 5.0: rebuilding the drug-gene interaction database for precision medicine and drug discovery platforms. Nucleic Acids Research. 52(D1):D1227-D1235."

  pmid2="37953380"

  citation3="Freshour, Kiwala, Cotto et al. 2021. Integration of the Drug-Gene Interaction Database (DGIdb 4.0) with open crowdsource efforts. Nucleic Acids Research. 49(D1):D1144-D1151."

  pmid3="33237278"

  citation4="Cotto, Wagner et al. 2018. DGIdb 3.0: a redesign and expansion of the drug-gene interaction database. Nucleic Acids Research. 46(D1):D1068-D1073."

  pmid4="29156001"

  citation5="Wagner et al. 2016. DGIdb 2.0: mining clinically relevant drug-gene interactions. Nucleic Acids Research. 44(D1):D1036-44."

  pmid5="26531824"

  citation6="Griffith, Griffith, et al. 2013. DGIdb: mining the druggable genome. Nature Methods. 10(12):1209-10."

  pmid6="24122041"
%}

{% include project
  title="Genome analysis of relapsed adult ALL case reveals personalized therapeutic strategy"

  description="Extensive genomic analyses were performed in an adult with post-allo relapsed B-ALL. Mutations were found in EP300, NF1, IKZF1, SETD2, RB1, PAX5, NF1, ETV6, and ZNF384. Transcriptome analysis identified aberrant overexpression of the FLT3 gene. Treatment with the FLT3 inhibitor sunitinib induced a rapid clinical and molecular response. This study demonstrates a powerful proof-of-principle that comprehensive genomic studies can sometimes reveal unexpected clinically actionable therapeutic targets."

  team="Kilannin Krysiak, Zachary Skidmore, Avinash Ramu, Alex Wagner, Katie Campbell, Robert Lesurf, Jasreet Hundal, Nicholas Spies, Benjamin Ainscough, Jason Walker"

  image="/assets/img/research/ALL1_GraphicalAbstract_neutral.png"
  citation="Griffith et al. 2016. Experimental Hematology. 44(7):603-13."

  pmid="27181063"
%}

{% include project
  title="Optimizing Cancer Genome Sequencing and Analysis"

  description="Tumors are typically sequenced to depths of 75-100x (exome) or 30-50x (whole genome). We demonstrated that current sequencing paradigms are inadequate for tumors that are impure, aneuploid or clonally heterogeneous. To reassess optimal sequencing strategies, we performed ultra-deep (up to ~312x) whole genome sequencing (WGS) and exome capture (up to ~433x) of a primary acute myeloid leukemia, its subsequent relapse, and a matched normal skin sample. We tested multiple alignment and variant calling algorithms and validated ~200,000 putative SNVs by sequencing them to depths of ~1,000x. Additional targeted sequencing provided over 10,000× coverage and ddPCR assays provided up to ~250,000x sampling of selected sites. We evaluated the effects of different library generation approaches, depth of sequencing, and analysis strategies on the ability to effectively characterize a complex tumor. This dataset, representing the most comprehensively sequenced tumor described to date, serves as an invaluable community resource."

  team="Kilannin Krysiak, Zach Skidmore, Avinash Ramu, Jason Walker, Lee Trani"

  image="/assets/img/research/AML31_Slider_Image.png"  
  citation="Griffith, Miller et al. 2015. Cell Systems. 1(3):210-223."

  pmid="26645048"
%}

<h2 data-magellan-destination="AI_and_machine_learning">AI and machine learning</h2>
<a name="AI_and_machine_learning"></a>

{% include project
  title="Searching the druggable genome using large language models"

  description="DGIdb provides an integrated resource for discovering and contextualizing drug-gene interactions, but it is accessed through structured web interfaces and API calls that require users to translate natural-language questions into database-specific queries. To allow DGIdb to be used through natural language, we developed the DGIdb Model Context Protocol (MCP) server, which gives large language models (LLMs) access to up-to-date information through the DGIdb API. We showed that the MCP server improves an LLM's ability to answer questions requiring accurate, current biomedical knowledge drawn from structured external resources. The server is openly available and can be used through the Claude desktop app."

  team="Lars Schimmelpfennig, Joshua McMichael, Adam Coffman, Susanna Kiwala, Kilannin Krysiak, Alex Wagner"

  citation="Schimmelpfennig et al. 2026. Searching the druggable genome using large language models. Bioinformatics. 42(9):btag632."

  pmid="42631692"

  image="/assets/img/research/DGIdb_CIViC_MCP_LLM.jpg"
%}

{% include project
  title="CIViC MCP: integrating large language models with the Clinical Interpretations of Variants in Cancer"

  description="Large language models (LLMs) offer a natural-language interface for discovering and summarizing curated oncology knowledge, but cannot guarantee coverage of specialized, rapidly updated resources like CIViC from pretraining alone. We developed the CIViC Model Context Protocol (MCP) server, which lets LLMs query the CIViC API directly so that users can ask complex questions and rapidly summarize expertly curated cancer variant interpretations. In benchmarking, the server improved the accuracy of clinical significance retrieval while avoiding the much greater latency of web-browsing agents. The server can be used through the Claude desktop app or hosted locally, and an MCP-supported chatbot is available to CIViC users at civicdb.org/mcp-chat."

  team="Lars Schimmelpfennig, Joshua McMichael, Adam Coffman, Mariam Khanfar, Jennie Yao, Jason Saliba, Arpad Danos, Susanna Kiwala, Alex Wagner"

  citation="Schimmelpfennig et al. 2026. CIViC MCP: integrating large language models with the Clinical Interpretations of Variants in Cancer. Bioinformatics Advances. 6(1):vbag209."

  pmid="42592377"

  image="/assets/img/research/CIViC_MCP_workflow.jpg"
%}

{% include project
  title="A deep learning approach to automate refinement of somatic variant calling"

  description="Accurate identification of somatic variants is essential for cancer genomic analysis, and manual review of automated variant calls is typically required as a final refinement step. However, manual refinement is time-consuming, costly, poorly standardized, and non-reproducible. We first published a standard operating procedure for manual somatic variant refinement, and then systematized the process using a deep learning model (DeepSVR) trained on 41,000 manually reviewed variants from 440 sequencing cases. The model accurately recapitulated manual refinement labels in three independent test sets and accurately predicted somatic variants confirmed by orthogonal validation sequencing, while reducing bias for variants otherwise subject to high inter-reviewer variability."

  team="Ben Ainscough, Erica Barnell, Katie Campbell, Kilannin Krysiak, Lana Sheta, Shahil Pema, Alina Schmidt, Miller Richters, Kelsy Cotto, Arpad Danos, Cody Ramirez, Zachary Skidmore, Nick Spies, Jasreet Hundal, Malik Sediqzad, Jason Kunisaki, Felicia Gomez, Lee Trani, Matthew Matlock, Alex Wagner"

  citation="Ainscough, Barnell et al. 2018. A deep learning approach to automate refinement of somatic variant calling from cancer sequencing data. Nature Genetics. 50(12):1735-1743."

  pmid="30397337"

  citation2="Barnell et al. 2019. Standard operating procedure for somatic variant refinement of sequencing data with paired tumor and normal samples. Genetics in Medicine. 21(4):972-981."

  pmid2="30287923"
%}
