## Medical image dataset acknowledgements

The files in this build are a selection from the releases listed below.
Images were decoded, converted to RGB, resized proportionally and padded to 224 × 224.
Processing can include intensity scaling, region cropping, label harmonisation, sampling and new internal partitions.
No author or institution listed here endorses this project. This file records the data sources. It does not assign a licence to model weights.

## COVID-CTset (3,195 images)

Rahimzadeh, Attar and Sakhaei (2021). COVID-CTset. Biomedical Signal Processing and Control, 102588.

[Original record or paper](https://doi.org/10.1016/j.bspc.2021.102588) · [Kaggle v3](https://www.kaggle.com/datasets/mohammadrahimzadeh/covidctset-a-large-covid19-ct-scans-dataset)
Mirror credited to Mohammad Rahimzadeh. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://www.kaggle.com/datasets/mohammadrahimzadeh/covidctset-a-large-covid19-ct-scans-dataset)
Selection and changes — We use the published COVID-19 and normal slice labels. Normal lung CT scans share one control label with IQ-OTH/NCCD. Only the first fold is read, and each TIFF is counted once even if it appears in two lists. The 16-bit grayscale images need intensity scaling before conversion to RGB.

## Paediatric pneumonia (4,864 images)

Kermany, Zhang and Goldbaum (2018). Labeled Optical Coherence Tomography (OCT) and Chest X-Ray Images for Classification. Mendeley Data v2.

[Original record or paper](https://doi.org/10.17632/rscbjbr9sj.2) · [Kaggle v2](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
Mirror credited to Paul Mooney. Kaggle field — Other (specified in description).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/rscbjbr9sj.2)
Selection and changes — We retain normal, bacterial pneumonia and viral pneumonia radiographs from the labelled paediatric collection. We read one copy of the folder tree and ignore the macOS metadata and nested copies.

## TBX11K Simplified (1,699 images)

Liu, Wu, Ban, Wang and Cheng (2020). Rethinking Computer-Aided Tuberculosis Diagnosis. CVPR. Simplified CSV by vbookshelf.

[Original record or paper](https://mmcheng.net/tb/) · [Kaggle v1](https://www.kaggle.com/datasets/vbookshelf/tbx11k-simplified)
Mirror credited to vbookshelf. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://mmcheng.net/tb/)
Selection and changes — We retain the TB and healthy groups. Healthy controls join the chest X-ray no-finding folder. We omit the broad sick-without-TB group because it overlaps several named findings. Multiple boxes in a radiograph yield one image. We exclude the unlabelled challenge test folder. The TB target combines the TB subtypes.

## IQ-OTH/NCCD lung cancer (1,054 images)

Al-Yasriy and Al-Huseiny. The IQ-OTH/NCCD lung cancer dataset. Original author upload and Mendeley Data v4.

[Original record or paper](https://doi.org/10.17632/bhmdr45bh2.4) · [Kaggle v1](https://www.kaggle.com/datasets/hamdallak/the-iqothnccd-lung-cancer-dataset)
Mirror credited to Hamdalla F. Al-Yasriy. Kaggle field — CC0: Public Domain.
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/bhmdr45bh2.4)
Selection and changes — We use normal, benign and malignant case folders. We map the source spelling “Bengin” to benign. These are case labels for CT slices. Multiple slices can describe the same patient. We retain the original record’s attribution requirement even though the Kaggle upload says CC0.

## GRAZPEDWRI-DX (3,600 images)

Nagy et al. (2022). A pediatric wrist trauma X-ray dataset for machine learning. Scientific Data. Medical University of Graz.

[Original record or paper](https://doi.org/10.1038/s41597-022-01328-z) · [Kaggle v1](https://www.kaggle.com/datasets/jasonroggy/grazpedwri-dx)
Mirror credited to RMA. Kaggle field — CC0: Public Domain.
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.1038/s41597-022-01328-z)
Selection and changes — We use the fracture-visible flag for paediatric wrist X-rays. The comparison group requires no visible-fracture flag and no AO fracture code. We skip uncertain diagnoses and films with an AO code but no visible fracture. We keep the original CC BY credit despite the mirror’s CC0 field.

## NIH ChestX-ray14 (17,908 images)

NIH Clinical Center. Wang et al. (2017). ChestX-ray8. CVPR. ChestX-ray14, resized to 224 × 224 by Khan Fashee Monowar.

[Original record or paper](https://www.kaggle.com/datasets/nih-chest-xrays/data) · [Kaggle v3](https://www.kaggle.com/datasets/khanfashee/nih-chest-x-ray-14-224x224-resized)
Mirror credited to Khan Fashee Monowar (Sawrup). Kaggle field — CC0: Public Domain.
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · [Reuse evidence](https://www.kaggle.com/datasets/nih-chest-xrays/data)
Selection and changes — We keep the 14 individual report-derived findings and No Finding. We exclude records with more than one finding to avoid assigning a single diagnosis to a multi-label image. No Finding describes the annotation only.

## Brain Tumor Data (6,597 images)

Ayesha Ghaffar (2024). Brain Tumor Data. Mendeley Data v1.

[Original record or paper](https://doi.org/10.17632/w4sw3s9f59.1) · [Kaggle v2](https://www.kaggle.com/datasets/orvile/brain-tumor-dataset)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/w4sw3s9f59.1)
Selection and changes — We distinguish glioma, meningioma, pituitary tumour and no tumour in the posted MRI categories. We do not blend these files with other copies of the same collection.

## CT KIDNEY (6,760 images)

M. N. Islam and colleagues. CT KIDNEY DATASET, Normal, Cyst, Tumor and Stone. Author upload on Kaggle.

[Original record or paper](https://www.kaggle.com/datasets/nazmul0087/ct-kidney-dataset-normal-cyst-tumor-and-stone) · [Kaggle v1](https://www.kaggle.com/datasets/nazmul0087/ct-kidney-dataset-normal-cyst-tumor-and-stone)
Mirror credited to MD NAZMUL ISLAM. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://www.kaggle.com/datasets/nazmul0087/ct-kidney-dataset-normal-cyst-tumor-and-stone)
Selection and changes — We preserve the four CT folder labels for cyst, normal, stone and tumour. These are slice-level targets from a kidney imaging collection.

## Digital Knee X-ray Images (1,579 images)

S. Gornale and P. Patravali (2020). Digital Knee X-ray Images. Mendeley Data v1.

[Original record or paper](https://doi.org/10.17632/t9ndx37v5h.1) · [Kaggle v2](https://www.kaggle.com/datasets/orvile/digital-knee-x-ray-images)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/t9ndx37v5h.1)
Selection and changes — We retain the five osteoarthritis grades from MedicalExpert-I. We exclude the second reader’s duplicate set of films.

## Dental OPG regions (2,060 images)

Waqas, Hasan, Khurshid and Kazmi (2024). OPG Dataset for Kennedy Classification of Partially Edentulous Arches. Mendeley Data v1.

[Original record or paper](https://doi.org/10.17632/ccw5mvg69r.1) · [Kaggle v1](https://www.kaggle.com/datasets/orvile/dental-opg-kennedy-dataset)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/ccw5mvg69r.1)
Selection and changes — We crop labelled regions from panoramic dental radiographs using the source YOLO boxes. The targets cover broken roots, periodontally compromised teeth and upper or lower arch regions. The arch suffixes follow names.txt. Counts refer to crops. We keep all regions of the same film in one split.

## AISSLab mammograms (261 images)

Al-Hejri et al. (2025). AISSLab Breast Cancer Dataset. Mendeley Data v2. Related studies at doi:10.3390/diagnostics13010089 and doi:10.1016/j.bbe.2024.08.007.

[Original record or paper](https://doi.org/10.17632/zp8yfhvndv.2) · [Kaggle v1](https://www.kaggle.com/datasets/orvile/aisslab-breast-cancer-dataset)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/zp8yfhvndv.2)
Selection and changes — We select only the mammogram image directories. We retain the source’s normal category and BI-RADS 2, 3, 4 and 5. We exclude ground-truth masks. A BI-RADS assessment is not a histology result.

## BUS-BRA (1,842 images)

Gómez-Flores, Gregorio-Calas and Pereira (2024). BUS-BRA. Medical Physics. doi:10.1002/mp.16812.

[Original record or paper](https://zenodo.org/records/8231412) · [Kaggle v2](https://www.kaggle.com/datasets/orvile/bus-bra-a-breast-ultrasound-dataset)
Mirror credited to Orvile. Kaggle field — Other (specified in description).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://zenodo.org/records/8231412)
Selection and changes — We read the original ultrasound images and combine the pathology group with each histology term. This distinguishes benign fibroadenoma from malignant invasive ductal carcinoma, for example. We skip masks and report small subgroups explicitly.

## FETAL_PLANES_DB (7,678 images)

Burgos-Artizzu et al. (2020). Common maternal-fetal ultrasound images. Zenodo. doi:10.1038/s41598-020-67076-5.

[Original record or paper](https://doi.org/10.5281/zenodo.3904280) · [Kaggle v1](https://www.kaggle.com/datasets/aliiahmadd/fetal-planes-zenodo)
Mirror credited to Alii Ahmadd. Kaggle field — Apache 2.0.
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.5281/zenodo.3904280)
Selection and changes — We keep abdomen, femur, thorax, maternal cervix and three named fetal brain planes. Heterogeneous Other labels are excluded. These are views. The original dataset licence governs the images even though the mirror lists Apache 2.0.

## MMOTU, 2D subset (1,469 images)

MMOTU study team, arXiv:2207.06799. Ovarian Tumor Ultrasound, 2D subset. Figshare record by Lang Li (2024).

[Original record or paper](https://doi.org/10.6084/m9.figshare.25115633.v1) · [Kaggle v1](https://www.kaggle.com/datasets/orvile/mmotu-ovarian-ultrasound-images-dataset)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.6084/m9.figshare.25115633.v1)
Selection and changes — We match the two classification text files to the original 2D ultrasound frames. We decode the eight numbered targets and exclude the segmentation annotations and contrast-enhanced video frames. Code 7 keeps the neutral label high-grade serous.

## PAD-UFES-20 (2,282 images)

Pacheco et al. (2020). PAD-UFES-20. Mendeley Data v1.

[Original record or paper](https://doi.org/10.17632/zr7vgbcyr2.1) · [Kaggle v1](https://www.kaggle.com/datasets/mahdavi1202/skin-cancer)
Mirror credited to Mahdavi.1202. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/zr7vgbcyr2.1)
Selection and changes — We join smartphone photographs to six diagnostic codes using the image filename. We retain only the image, its target and a one-way grouping key. We exclude the demographic and clinical variables.

## RFMiD (2,437 images)

Pachade et al. (2021). Retinal Fundus Multi-Disease Image Dataset. Data 6(2), 14. IEEE DataPort doi:10.21227/s3g7-st65.

[Original record or paper](https://doi.org/10.3390/data6020014) · [Kaggle v1](https://www.kaggle.com/datasets/andrewmvd/retinal-disease-classification)
Mirror credited to Larxel. Kaggle field — Other (specified in description).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.3390/data6020014)
Selection and changes — We join each label CSV to its own image folder because the numeric IDs restart in each partition. We retain clear negative records and single-finding records. We omit multi-finding cases. The creators state the dataset licence in their paper. The Kaggle mirror has an Other field.

## Kermany OCT v3 (6,726 images)

Kermany, Zhang and Goldbaum (2018). Large Dataset of Labeled Optical Coherence Tomography and Chest X-Ray Images. Mendeley Data v3. Resized by Fahad Al Islam.

[Original record or paper](https://doi.org/10.17632/rscbjbr9sj.3) · [Kaggle v1](https://www.kaggle.com/datasets/zyanislam/kermany-retinal-oct-v3-256)
Mirror credited to Fahad Al Islam. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/rscbjbr9sj.3)
Selection and changes — We take labelled scans for CNV, diabetic macular oedema, drusen and normal from the resized OCT release. We use the integer patient component of each filename. The mirror has already resized these scans to 256 × 256.

## OCTDL (2,009 images)

Kulyabin et al. (2024). OCTDL, Optical Coherence Tomography Dataset for Image-Based Deep Learning Methods. Mendeley Data v4.

[Original record or paper](https://doi.org/10.17632/sncdhf53xc.4) · [Kaggle v1](https://www.kaggle.com/datasets/orvile/octdl-optical-coherence-tomography-dataset)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/sncdhf53xc.4)
Selection and changes — We map the seven OCTDL diagnoses from the official label table. The normal and diabetic macular oedema classes are shared with Kermany OCT. We keep age-related macular degeneration separate from CNV.

## Barcelona peripheral blood cells (12,596 images)

Acevedo, Merino, Alférez, Molina, Boldú and Rodellar (2020). A dataset for microscopic peripheral blood cell images. Mendeley Data v1.

[Original record or paper](https://doi.org/10.17632/snkd93bnjr.1) · [Kaggle v1](https://www.kaggle.com/datasets/orvile/microscopic-peripheral-blood-cell-images)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/snkd93bnjr.1)
Selection and changes — We retain eight morphological groups including platelets, erythroblasts and immature granulocytes. These peripheral blood cells remain distinct from bone marrow cell crops.

## Bone marrow cytomorphology (22,612 images)

Matek, Krappe, Münzenmayer, Haferlach and Marr (2021). An Expert-Annotated Dataset of Bone Marrow Cytology in Hematologic Malignancies. TCIA.

[Original record or paper](https://doi.org/10.7937/TCIA.AXH3-T579) · [Kaggle v2](https://www.kaggle.com/datasets/andrewmvd/bone-marrow-cell-classification)
Mirror credited to Larxel. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.7937/TCIA.AXH3-T579)
Selection and changes — We recover cell type from the parent code above any numbered shard folders. We remove artefact, unidentifiable and miscellaneous codes. Their inclusion would make acquisition quality a target.

## Liquid-based cervical cytology (962 images)

Hussain, B. Mahanta, Borah and Ray Das (2019). Liquid based cytology pap smear images for multi-class diagnosis of cervical cancer. Mendeley Data v1.

[Original record or paper](https://doi.org/10.17632/zddtpgzv63.1) · [Kaggle v2](https://www.kaggle.com/datasets/blank1508/mendeley-lbc-cervical-cancer)
Mirror credited to blank1508. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.17632/zddtpgzv63.1)
Selection and changes — We retain four cytology categories covering negative slides, low-grade and high-grade squamous intraepithelial lesions, and squamous cell carcinoma.

## GCHTID (14,400 images)

Lou et al. (2024). Gastric Cancer Histopathology Tissue Image Dataset. Figshare. Related publication doi:10.1038/s41597-025-04489-9.

[Original record or paper](https://doi.org/10.6084/m9.figshare.25954813) · [Kaggle v1](https://www.kaggle.com/datasets/orvile/gastric-cancer-histopathology-tissue-image-dataset)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.6084/m9.figshare.25954813)
Selection and changes — We read the eight tissue codes from the gastric pathology patch folders. The DOI here is the HMU-GC-HE-30K deposit linked by the authors in the paper. We ignore the clinical records and preserve the organ prefix in every label.

## NCT-CRC-HE-100K (14,400 images)

Kather, Halama and Marx (2018). 100,000 histological images of human colorectal cancer and healthy tissue. Zenodo.

[Original record or paper](https://doi.org/10.5281/zenodo.1214456) · [Kaggle v1](https://www.kaggle.com/datasets/imrankhan77/nct-crc-he-100k)
Mirror credited to Imran Khan. Kaggle field — CC0: Public Domain.
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.5281/zenodo.1214456)
Selection and changes — We use the eight tissue categories in the colour-normalised colorectal patch collection. The background-only class is excluded. We credit the original CC BY release even though this mirror lists CC0.

## EBHI-SEG (2,227 images)

MIaMIA Group (2022). EBHI-SEG. Shi et al. (2023), enteroscope biopsy histopathology. Figshare. doi:10.3389/fmed.2023.1114673.

[Original record or paper](https://doi.org/10.6084/m9.figshare.21540159.v1) · [Kaggle v1](https://www.kaggle.com/datasets/orvile/ebhi-seg-colorectal-cancer)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://doi.org/10.6084/m9.figshare.21540159.v1)
Selection and changes — We use the six diagnostic categories of the biopsy images. Only the image directories are read. The matching segmentation labels are excluded.

## HyperKvasir (10,615 images)

Jha, Borgli et al. (2019), OSF. Borgli et al. (2020). HyperKvasir. Scientific Data. Original release doi:10.17605/OSF.IO/MH9SJ.

[Original record or paper](https://doi.org/10.1038/s41597-020-00622-y) · [Kaggle v1](https://www.kaggle.com/datasets/tansyab1/hyperkvasir)
Mirror credited to Tan Sy NGUYEN. Kaggle field — Unknown.
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://github.com/simula/hyper-kvasir/blob/master/LICENSE.md)
Selection and changes — We use 23 named endoscopic classes, including anatomical landmarks, interventions, findings and view quality. The mirror leaves its licence field unspecified. The original authors explicitly license the labelled images under CC BY 4.0. We require the labelled release index and use only matching images.

## GastroVision (7,999 images)

Jha et al. (2023). GastroVision, A Multi-class Endoscopy Image Dataset for Computer Aided Gastrointestinal Disease Detection. OSF 84e7f.

[Original record or paper](https://osf.io/84e7f/) · [Kaggle v1](https://www.kaggle.com/datasets/orvile/gastrovision-gastrointestinal-disease-detection)
Mirror credited to Orvile. Kaggle field — Attribution 4.0 International (CC BY 4.0).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Reuse evidence](https://osf.io/84e7f/)
Selection and changes — We preserve 27 folder labels including ulcers, varices, colorectal cancer and the presence of accessories. Matching landmark and procedure labels are combined across endoscopy sources.

## Otoscopic Image Dataset (2,922 images)

UCI Machine Learning, Kaggle uploader. Otoscopic Image Dataset, version 1.

[Original record or paper](https://www.kaggle.com/datasets/ucimachinelearning/otoscopic-image-dataset) · [Kaggle v1](https://www.kaggle.com/datasets/ucimachinelearning/otoscopic-image-dataset)
Mirror credited to UCI Machine Learning. Kaggle field — CC0: Public Domain.
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · [Reuse evidence](https://www.kaggle.com/datasets/ucimachinelearning/otoscopic-image-dataset)
Selection and changes — We retain acute and chronic otitis media, cerumen impaction, myringosclerosis and normal. The data card gives no patient linkage. Treat the groups as image categories.
