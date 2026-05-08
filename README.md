# AntiAngioPred: Anti-Angiogenic Peptide Prediction Server

Welcome to the official repository for AntiAngioPred, a machine learning-based platform developed for predicting anti-angiogenic peptides involved in inhibiting blood vessel formation associated with tumor growth and cancer progression.

Web Server:  
http://clri.res.in/subramanian/tools/antiangiopred/

Mirror Server:  
http://crdd.osdd.net/raghava/antiangiopred/

---

## Brief Description

Angiogenesis is the biological process responsible for the formation of new blood vessels and plays a major role in tumor development and cancer metastasis. Anti-angiogenic peptides can suppress this process and are therefore considered promising therapeutic agents for cancer treatment.

AntiAngioPred was developed to computationally identify anti-angiogenic peptides using sequence-based machine learning approaches. The study analyzed experimentally validated anti-angiogenic peptides and identified characteristic residue preferences, motifs, and positional patterns associated with angiogenesis inhibition.

Multiple predictive models were developed using amino acid composition, dipeptide composition, and binary profile patterns combined with machine learning classifiers such as Support Vector Machines (SVM), Random Forest, Naïve Bayes, and Neural Networks.

The platform provides prediction, peptide screening, and peptide mutation analysis modules through a user-friendly web interface for researchers working in peptide therapeutics and computational oncology.

---

## Citation

Ramaprasad, A. S. E., Singh, S., Raghava, G. P. S., & Venkatesan, S. (2015).  
AntiAngioPred: A Server for Prediction of Anti-Angiogenic Peptides.  
PLOS ONE, 10(9), e0136990.  
https://doi.org/10.1371/journal.pone.0136990

---

## About the Platform

AntiAngioPred is an in silico prediction system developed for identifying anti-angiogenic peptides from peptide sequences using machine learning techniques.

The platform performs:

* Anti-angiogenic peptide prediction
* Multiple peptide screening
* Mutational analysis of peptides
* Peptide analog generation

The prediction models were trained on experimentally validated peptides collected from:

* Published literature
* Patents
* Swiss-Prot derived negative datasets

---

## Key Features

Machine Learning Models

* Support Vector Machine (SVM)
* Random Forest (RF)
* Naïve Bayes
* Logistic Regression
* Multilayer Perceptron (MLP)
* IBk Classifier
* J48 Decision Trees

Sequence Features

* Amino acid composition (AAC)
* Dipeptide composition (DPC)
* Binary profile patterns (BPP)

Biological Analysis

* Residue preference analysis
* Positional residue analysis
* Motif extraction using MERCI
* Terminus-specific peptide analysis

---

## Dataset Information

Positive Dataset

* 257 experimentally validated anti-angiogenic peptides collected
* Redundancy reduced to 135 peptide sequences using CD-HIT

Negative Dataset

* 135 random peptide fragments extracted from Swiss-Prot proteins

Independent Dataset

* 28 positive sequences
* 28 negative sequences

Random Datasets

* Five additional random negative datasets generated for reliability testing

---

## Important Residue Preferences

Preferred residues in anti-angiogenic peptides:

* Cys (C)
* Pro (P)
* Ser (S)
* Arg (R)
* Trp (W)
* Thr (T)
* Gly (G)

Under-represented residues:

* Ala (A)
* Asp (D)
* Ile (I)
* Leu (L)
* Val (V)
* Phe (F)

Prominent motifs identified:

* CG-G
* TC
* SC
* SP-S
* W-S-C
* WS-C
* S-T-C

---

## Performance Summary

Amino Acid Composition Model

* Accuracy = 80.9%
* MCC = 0.62

Dipeptide Composition Model

* Accuracy = 75.9%
* MCC = 0.52

Binary Profile Model

* Accuracy = 77.6%
* MCC = 0.55

Independent Dataset Performance

* Accuracy = 75%
* MCC = 0.51

---

## Methodology

Prediction models were developed using:

* Ten-fold cross validation
* Independent dataset validation
* SVMlight
* WEKA machine learning package

Feature extraction techniques included:

* Amino acid composition
* Dipeptide composition
* Binary encoding
* Motif analysis

---

## Applications

* Cancer peptide therapeutics
* Anti-angiogenic drug discovery
* Peptide-based cancer treatment research
* Computational oncology
* Bioinformatics and machine learning studies

---

## Contact & Authors
Prof. Gajendra P. S. Raghava
Email: raghava@iiitd.ac.in
IIIT Delhi

Developed at:

* Central Leather Research Institute (CLRI), Chennai
* CSIR-Institute of Microbial Technology, Chandigarh

---

## License

This work is distributed under the  
Creative Commons Attribution License (CC BY 4.0)

---

## Acknowledgements

Supported by:

* Department of Biotechnology (DBT), India
* Council of Scientific and Industrial Research (CSIR)

We acknowledge all researchers contributing to anti-angiogenic peptide research.

---

## Source

Paper extracted from uploaded PDF. :contentReference[ :0]{index=0}
