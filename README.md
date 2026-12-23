# CHILD_MEMORABILITY_BEHAVIORAL

Data and analysis code for Guo & Bainbridge (2023).

**Citation for use of data or code:** Guo, X. H., & Bainbridge, W. A. (2023). Children develop adult-like visual sensitivity to image memorability by the age of 4. *Journal of Experimental Psychology: General*, 153(2), 531.

For questions about the data or code, email hannahguo(at)uchicago(dot)edu.

---

## Repository contents

| File | Type | Description |
|---|---|---|
| `adult_experiment_scene_raw_subject_data.csv` | Data | Raw subject-level data for the adult scene experiment |
| `adult_experiment_animal_raw_subject_data.csv` | Data | Raw subject-level data for the adult animal experiment |
| `adult_experiment_scene_image_data.csv` | Data | Image-level memorability scores for the adult scene images |
| `adult_experiment_animal_image_data.csv` | Data | Image-level memorability scores for the adult animal images |
| `child_dataset_image_data.csv` | Data | Image-level adult, ResMem, and child memory scores for the child-study images |
| `convertAMTomatImages.m` | Code (MATLAB) | Converts raw data from the adult memorability (continuous recognition) task into subject- and image-level memory performance data |
| `Data_Analysis_scene_22-Feb-2022.mat` | Data (MATLAB) | Output of `convertAMTomatImages.m` for the adult scene experiment |

---

**Abbreviations**
- HR = Hit Rate
- FAR = False Alarm Rate
- ResMem = a residual neural network that predicts image memorability ([Needell & Bainbridge, 2022](https://github.com/Brain-Bridge-Lab/resmem))

---

## Number codes

Used in the raw subject data files (1 and 2) and in `convertAMTomatImages.m`.

**Image Type**

| Code | Meaning |
|---|---|
| 0 | FIXATION |
| 1 | TARGET |
| 2 | TARGET REPEAT |
| 3 | FILLER |
| 4 | VIGILANCE REPEAT |

**Performance**

| Code | Meaning |
|---|---|
| 11 | HIT |
| 12 | MISS |
| 13 | FALSE ALARM |
| 14 | CORRECT REJECTION |
