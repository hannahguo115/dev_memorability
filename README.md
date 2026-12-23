# CHILD_MEMORABILITY_PROJECT

Data and analysis code for Guo & Bainbridge (2023).

**Citation for use of data or code:** Guo, X. H., & Bainbridge, W. A. (2023). Children develop adult-like visual sensitivity to image memorability by the age of 4. *Journal of Experimental Psychology: General*, 153(2), 531.

For questions about the data or code, email hannahguo(at)uchicago(dot)edu.

---

## Repository contents

| File | Type | Description |
|---|---|---|
| `adult_experiment_scene_raw_subject_data.csv` | Data | Raw subject-level data for the adult scene experiment |
| `adult_experiment_animal_raw_subject_data.csv` | Data | Raw subject-level data for the adult animal experiment |
| `adult_experiment_scene_image_data.csv` | Data | Image-level memorability scores for the scene images |
| `adult_experiment_animal_image_data.csv` | Data | Image-level memorability scores for the animal images |
| `child_dataset_image_data.csv` | Data | Image-level adult, ResMem, and child memory scores for the child-study images |
| `convertAMTomatImages.m` | Code (MATLAB) | Converts Amazon Mechanical Turk (AMT) output from the adult memorability task into subject- and image-level performance data |
| `Data_Analysis_scene_22-Feb-2022.mat` | Data (MATLAB) | Output of `convertAMTomatImages.m` for the adult scene experiment |

---

## Data files

1. **`adult_experiment_scene_raw_subject_data.csv`**: Raw subject-level data for the adult scene experiment (116 participants). Each row is one participant. Columns:
   - `SubjectID`: anonymized participant number
   - `ImageNameSequence`: semicolon-separated sequence of image files shown (including `fixation.jpg` between images)
   - `ImageTypeSequence`: semicolon-separated image type code for each trial (see number codes below)
   - `PerformanceSequence`: semicolon-separated performance code for each trial (see number codes below)

2. **`adult_experiment_animal_raw_subject_data.csv`**: Raw subject-level data for the adult animal experiment (148 participants). Same columns as file 1.

3. **`adult_experiment_scene_image_data.csv`**: Image-level data (`AdultHR`, `AdultFAR`, `ResMemHR`) for 59 scene images, including the 20 scene images from the child dataset.

4. **`adult_experiment_animal_image_data.csv`**: Image-level data (`AdultHR`, `AdultFAR`, `ResMemHR`) for 60 animal images, including the 8 animal images from the child dataset.

5. **`child_dataset_image_data.csv`**: Image-level data for the 20 scene images and 8 animal images from the child dataset. Columns:
   - `AdultHR`, `AdultFAR`: adult hit rate and false alarm rate
   - `ResMemHR`: ResMem-predicted memorability
   - `ResMemHRAnimalScenePairs`: ResMem-predicted memorability for the animal–scene image pairs
   - `ChildOverallAccuracy`: child memory accuracy across all children
   - `Age3Accuracy`, `Age4Accuracy`, `Age5Accuracy`: child memory accuracy by age group
   - `Delay1Accuracy`, `Delay2Accuracy`, `Delay3Accuracy`: child memory accuracy by delay condition

6. **`Data_Analysis_scene_22-Feb-2022.mat`**: MATLAB file produced by `convertAMTomatImages.m` for the adult scene experiment. It contains two structures:
   - `subdata`: one entry per participant, with the image order (`imorder`), image type order (`imtypeorder`), performance order (`perforder`), and summary counts of hits, misses, false alarms, and correct rejections for targets and fillers
   - `imdata`: one entry per image, with the participants who saw it, trial-level image types and performance, and summed hits, misses, false alarms, and correct rejections for targets and fillers

**Abbreviations**
- HR = Hit Rate
- FAR = False Alarm Rate
- ResMem = a residual neural network that predicts image memorability ([Needell & Bainbridge, 2022](https://github.com/Brain-Bridge-Lab/resmem))

---

## Code

### `convertAMTomatImages.m`

This MATLAB script takes the raw output of the online continuous-recognition memorability task run on Amazon Mechanical Turk and converts it to MATLAB-ready memory performance data.

**What it does**
1. Reads one or more AMT batch result CSV files.
2. For each approved participant, parses the image sequence, image type sequence, and performance sequence, and removes fixation trials.
3. Renames a few image files whose names overlap with others (for example, `polar bear.jpg` → `pb.jpg`, so it isn't confused with `bear.jpg`).
4. Merges responses made during the fixation that follows an image with the response to that image, so a late key press still counts as a hit or false alarm.
5. Computes per-participant counts of hits, misses, false alarms, and correct rejections for target and filler (vigilance) images.
6. Aggregates the same counts by image across participants.
7. Removes one excluded scene target (`sun_aeherdtnoxxjvwsm.jpg`) and saves `imdata` and `subdata` to `Data_Analysis_scene_<date>.mat`.

**How to use it**
1. Open the CSV produced by Mechanical Turk in Excel, replace all `,` with `;`, and save the file.
2. Set `csvfiles` (near the top of the script) to the AMT CSV file(s) you want to process.
3. Optionally change `matsavefile` to the name of the output file. By default the current date is appended so earlier files aren't overwritten.
4. Run the script in MATLAB.

Image-level memorability can then be computed from `imdata` as:
- HR = `target.hits / (target.hits + target.misses)`
- FAR = `target.falsealarms / (target.falsealarms + target.correctrejections)`

(Code for this step is included, commented out, at the end of the script.)

> **Note:** the raw AMT batch files contain Mechanical Turk Worker IDs and are not included in this repository. The anonymized trial sequences are in the `*_raw_subject_data.csv` files.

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
