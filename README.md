# SNAP_IA_PROTOCOL
Those analyses follow a protocol named SNAP-IA

Citation: Vidal, J. P., Forno, G., Hornberger, M., Cuadra, M. B., Danet, L., Kumar, V. J., ... & Barbeau, E. J. (2026). Standardized methodology for assessing the presence, variants and area of the interthalamic adhesion using anatomical MRI (SNAP-IA): multicentric validation on 565 healthy individuals and multiple neurological disorders. Brain Structure and Function, 231(3), 42.
![image](https://github.com/user-attachments/assets/efd2737d-d364-465e-80fd-dbe729bcd5e1)

# SNAP_IA_AHDC
Interthalamic adhesion's masks on the Structural and functional MRI dataset from the Adolescent Health and Development in Context (AHDC) study in Columbus, Ohio
All associated T1w MRIs are publicly available: [https://openneuro.org/datasets/ds000030/versions/00016](https://openneuro.org/datasets/ds005896/versions/1.0.0)

The Overlap_AHDC.zip file contains all the IA's masks by subject. Those masks are the overlap of two raters' segmentation when the Dice coefficient was superior to 0.80, demonstrating high agreement. 

AHDC_PVE_results.ods file is the FSL FAST segmentation output sheet overlapped with the IA's mask to estimate the partial volume effect (PVE, i.e mean rate of CSV). 

AHDC_analysis_github.ods is the file with the IA's characterization, including its presence or absence, anatomical variant, and area corrected by the PVE. 
