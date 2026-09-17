# Command Line Interface (CLI)

GRIME AI exposes several subcommands through its command-line interface. Run them from the `src` folder as a module so the `GRIME_AI` package resolves:

```bat
python -m GRIME_AI.main <command> [options]
```

Running `python -m GRIME_AI.main` with no arguments launches the GUI.

**Commands**

- [`triage`](#triage) — image quality control (brightness, blur, rotation)
- [`slice`](#slice) — extract a horizontal slice band from each image
- [`coco`](#coco) — build a COCO annotation file from images and masks
- [`segment`](#segment) — run inference with a trained model
- [`train`](#train) — train / fine-tune a model from a site config (headless)
- [`roi`](#roi) — ROI feature extraction on image/mask pairs
- [`colorseg`](#colorseg) — Color Segmentation feature extraction (headless)
- [Site Config Editor](#site-config-editor-standalone) — standalone config script (not a `main.py` subcommand)

## Global options

These are accepted on the top-level parser, alongside or independently of any subcommand.

| Option | Description |
| --- | --- |
| `-v`, `--version` | Print the version and exit. `-v` prints the bare version string; `--version` prints version, release, build date, commit SHA, and Python version. |
| `-h`, `--help` | Print the global help followed by the help for the `triage`, `slice`, `segment`, `roi`, and `colorseg` subcommands, then exit. |

**API keys (session-only)**

Keys supplied here are applied for the current run only and are never written to `api_keys.ini`. Use these for CI jobs and batch scripts where storing a key on disk is undesirable.

| Option | Description |
| --- | --- |
| `--neon-token <TOKEN>` | NEON API token. |
| `--neon-token-file <PATH>` | Path to a `.txt` file containing the NEON API token. |
| `--usgs-api-key <KEY>` | USGS Water Data API key. |
| `--usgs-api-key-file <PATH>` | Path to a `.txt` file containing the USGS Water Data API key. |

`--neon-token` and `--neon-token-file` are mutually exclusive, as are `--usgs-api-key` and `--usgs-api-key-file`. If a key cannot be applied, a `[WARN]` is printed and the run continues.

## triage

Screen a folder of images for quality problems: brightness out of range, blur, and (optionally) rotation relative to a reference image. Flagged images can be moved to a subfolder and a report generated.

**Usage**

```bat
python -m GRIME_AI.main triage --folder <dir> [options]
```

**Arguments**

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `-f`, `--folder` | Yes | — | Folder of images to process. |
| `-m`, `--min` | No | `65.0` | Minimum brightness. |
| `-x`, `--max` | No | `180.0` | Maximum brightness. |
| `-b`, `--blurthreshold` | No | `17.5` | Blur threshold for the FFT check. |
| `-s`, `--shift` | No | `60` | FFT shift size for blur estimation. |
| `-a`, `--alignment` | No | `False` | Correct rotated images. |
| `-d`, `--delta` | No | `0.25` | Rotation tolerance for over/under-rotation. |
| `-i`, `--image` | No | — | Image used as ground truth for the rotation angle. |
| `-p`, `--poly` | No | `False` | Save polyline images. |
| `-r`, `--report` | No | `True` | Generate a report. |
| `-v`, `--move` | No | `True` | Move flagged images to a subfolder. |

**Example**

```bat
python -m GRIME_AI.main triage ^
  --folder "D:\images\pecos" ^
  --min 70 --max 175 ^
  --blurthreshold 15
```

## slice

Extract a fixed-width horizontal band (a "slice") centered on a given pixel row from every image in a folder. Useful for building composite slice imagery.

**Usage**

```bat
python -m GRIME_AI.main slice --center <px> --width <px> --folder <dir>
```

**Arguments**

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `-c`, `--center` | Yes | `0` | Center of the slice, in pixels. |
| `-w`, `--width` | Yes | `20` | Width of the slice, in pixels. |
| `-f`, `--folder` | Yes | — | Folder of images to process. |

**Example**

```bat
python -m GRIME_AI.main slice ^
  --center 540 --width 24 ^
  --folder "D:\images\pecos"
```

## coco

Generate a COCO-format annotation JSON from a folder of images and their masks. A single shared mask can be applied to every image, or per-image masks used if present.

**Usage**

```bat
python -m GRIME_AI.main coco --folder <dir> [--shared-mask <file>] [--output <file>]
```

**Arguments**

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--folder` | Yes | — | Folder containing image files (and optional masks). |
| `--shared-mask` | No | — | Use this single mask file for all images in the folder. |
| `--output` | No | — | Override the output JSON file path. |

**Example**

```bat
python -m GRIME_AI.main coco ^
  --folder "D:\annotations\pecos" ^
  --shared-mask "D:\annotations\pecos\water_mask.png" ^
  --output "D:\annotations\pecos\annotations.json"
```

## segment

Run inference with a trained GRIME AI model on a single image or a folder of images, writing masks, probability maps, diagnostic panels, and/or copies of the source images to an output folder.

**Usage**

```bat
python -m GRIME_AI.main segment --model <checkpoint> (--image <file> | --folder <dir>) --output <dir> --mode <sam2|segformer> [options]
```

**Arguments**

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--model` | Yes | — | Path to the trained model checkpoint (`.torch`). |
| `--image` | One of `--image` / `--folder` | — | Path to a single input image. |
| `--folder` | One of `--image` / `--folder` | — | Path to a folder of images. |
| `--output` | Yes | — | Output folder for results. Created if it does not exist. |
| `--mode` | Yes | — | Segmentation model type: `sam2` or `segformer`. |
| `--category-id` | No | `1` | Label category ID to segment. |
| `--category-name` | No | `Vegetation` | Label category name. |
| `--model-cfg` | No | `sam2.1_hiera_l.yaml` | SAM2 model config YAML. |
| `--threshold` | No | `0.2` | Probability threshold for the SegFormer mask. |

The command exits with status `1` if `--model` does not point to an existing file. Inference runs on CUDA when available, otherwise on CPU.

### Output options

These four toggles mirror the **Output Options** group box in the ML Image Processing dialog's Segment tab, and all four default to on, matching the GUI defaults.

| Option | Default | Description |
| --- | --- | --- |
| `--save-masks` / `--no-save-masks` | on | Save predicted binary mask PNGs. |
| `--save-probability-maps` / `--no-save-probability-maps` | on | Save per-pixel probability maps. |
| `--copy-original-images` / `--no-copy-original-images` | on | Copy each source image into the output folder. |
| `--save-diagnostic-panels` / `--no-save-diagnostic-panels` | on | Save side-by-side diagnostic panel images. |

The resolved settings are echoed at startup:

```
[GRIME AI] Output options:
[GRIME AI]   Save predicted masks:    True
[GRIME AI]   Save probability maps:   True
[GRIME AI]   Copy original images:    True
[GRIME AI]   Save diagnostic panels:  True
```

### Deprecated flags

| Deprecated | Replacement |
| --- | --- |
| `--no-mask` | `--no-save-masks` |
| `--no-copy` | `--no-copy-original-images` |

Both are still accepted so existing scripts and batch jobs keep working, and an explicit deprecated flag still wins. Each prints a `NOTE:` line when used. Use the new names in new work.

**Examples**

Segment a single image with a SAM2 model:

```bat
python -m GRIME_AI.main segment ^
  --model "models\sam2\pecos_best.torch" ^
  --image "D:\images\pecos\2024-06-01.jpg" ^
  --output "D:\results\pecos" ^
  --mode sam2
```

Segment a whole folder with a SegFormer model at a custom threshold, masks only:

```bat
python -m GRIME_AI.main segment ^
  --model "models\segformer\pecos_best.torch" ^
  --folder "D:\images\pecos" ^
  --output "D:\results\pecos" ^
  --mode segformer ^
  --threshold 0.35 ^
  --no-save-probability-maps ^
  --no-save-diagnostic-panels ^
  --no-copy-original-images
```

## train

Train or fine-tune a model from a site configuration, headless. Hyperparameters (learning-rate sweep, epochs, optimizer, splits, hold-out seasons, and so on) and the dataset selection are read from the site config JSON. The training label, validation overlay behavior, and learning-rate scheduler settings may come from the config or be overridden on the command line.

**Usage**

```bat
python -m GRIME_AI.main train --config <site_config.json> --mode <sam2|segformer> [options]
```

**Arguments**

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--config` | Yes | — | Path to a `site_config.json` (as produced by the Training tab or the Site Config editor). |
| `--mode` | Yes | — | Model type to train: `sam2` or `segformer`. |
| `--label` | No | config value | Training category to train against, overriding `train_model.TRAINING_CATEGORIES` in the config. Accepts `'id - name'`, a bare name, or a bare id. Required when the config does not already specify one. |

The command exits with status `1` if `--config` does not point to an existing file.

### Validation overlay options

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--validation-overlay-mode` | No | config value, else `last` | When to write validation overlay PNGs. One of `last`, `every`, `interval`. |
| `--validation-overlay-interval` | No | config value, else `5` | Write overlays every N epochs. Only used when the mode is `interval`. Must be >= 1. |
| `--validation-overlay-samples` | No | config value, else `5` | Number of validation images to write overlays for on each overlay-writing epoch. Must be >= 1. |

`--validation-overlay-mode` takes a keyword, not a number:

| Value | Behavior |
| --- | --- |
| `last` | Final epoch only. This is the default when neither the flag nor the config sets a mode. |
| `every` | Every epoch. |
| `interval` | Every N epochs, where N comes from `--validation-overlay-interval`. |

Overlays are written at least once regardless of the mode, even if training stops early.

To write overlays on every epoch:

```bat
python -m GRIME_AI.main train ^
  --config "site_config.json" --mode sam2 ^
  --validation-overlay-mode every
```

Passing an interval or sample count below `1` prints an `[ERROR]` and exits with status `1`.

### Learning-rate scheduler options

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--lr-scheduler` | No | config value | Enable the ReduceLROnPlateau scheduler. |
| `--no-lr-scheduler` | No | config value | Disable the scheduler and hold the learning rate fixed. |
| `--lr-scheduler-factor` | No | config value | Multiply the learning rate by this on each plateau. |
| `--lr-scheduler-patience` | No | config value | Epochs without improvement before the learning rate drops. Keep this below `--patience` in the config. |
| `--lr-scheduler-min-lr` | No | config value | Floor for the learning rate, e.g. `1e-7`. |

### How overrides are applied

Every option in the two tables above overrides the corresponding key in the site config, and **only when the flag is passed**. An unflagged run uses whatever the config already specifies, so a config prepared in the GUI can be reused unchanged. Each override is echoed at startup, followed by the resolved overlay settings:

```
[GRIME AI] Training mode: SAM2
[GRIME AI] Config:        site_config.json
[GRIME AI] Site:          Pecos
[GRIME AI] Override:      validation_overlay_mode = every
[GRIME AI] Overlays:      mode=every interval=5 samples=5
```

### About `--label`

The label is resolved against the annotation files (`instances_default.json`) in the config's `selected_folders`, so only categories that actually exist in the selected datasets are accepted. Three forms are equivalent:

| Form | Example |
| --- | --- |
| Full `id - name` | `--label "1 - water"` |
| Bare name (case-insensitive) | `--label water` |
| Bare id | `--label 1` |

Resolution happens before the model is initialized, so an invalid label fails immediately rather than after setup. The command exits with status `1` and prints the available categories when:

- the label is not found in the selected datasets, or
- no `--label` is given **and** the config does not set `train_model.TRAINING_CATEGORIES`.

Use [`--list-labels`](#training-label) on the Site Config Editor to see the valid categories for a config.

**Examples**

Train a SAM2 model using the label already stored in the config:

```bat
python -m GRIME_AI.main train ^
  --config "C:\Users\you\Documents\GRIME-AI\settings\site_config.json" ^
  --mode sam2
```

Train against a specific category, overriding the config:

```bat
python -m GRIME_AI.main train ^
  --config "C:\Users\you\Documents\GRIME-AI\settings\site_config.json" ^
  --mode sam2 ^
  --label water
```

Train a SegFormer model from the same config:

```bat
python -m GRIME_AI.main train ^
  --config "C:\Users\you\Documents\GRIME-AI\settings\site_config.json" ^
  --mode segformer
```

Overlays every epoch, eight samples per epoch, with a scheduler:

```bat
python -m GRIME_AI.main train ^
  --config "site_config.json" ^
  --mode sam2 ^
  --validation-overlay-mode every ^
  --validation-overlay-samples 8 ^
  --lr-scheduler ^
  --lr-scheduler-patience 3 ^
  --lr-scheduler-min-lr 1e-7
```

Overlays every third epoch, scheduler explicitly off:

```bat
python -m GRIME_AI.main train ^
  --config "site_config.json" ^
  --mode sam2 ^
  --validation-overlay-mode interval ^
  --validation-overlay-interval 3 ^
  --no-lr-scheduler
```

## roi

Run ROI (region-of-interest) feature extraction on image/mask pairs. In `analyze` mode it prints metrics for a single pair; in `extract` mode it batches every pair in the folder and writes CSV, XLSX, and optional aligned XLSX output.

> **Not the same as [`colorseg`](#colorseg).** `roi` works from image/mask pairs and the ROI Analyzer path. `colorseg` runs the Color Segmentation feature set (intensity, entropy, HSV clusters, texture, greenness) over whole images and/or ROIs read from an ROI_Masks file.

**Usage**

```bat
python -m GRIME_AI.main roi --folder <dir> --mode <analyze|extract> [options]
```

**Arguments**

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--folder` | Yes | — | Folder containing image/mask pairs. |
| `--mode` | Yes | — | `analyze` (metrics for one pair to stdout) or `extract` (batch all pairs to CSV/XLSX). |
| `--image` | No | — | (`analyze` only) Specific image filename in `--folder`. If omitted, the first pair is used. |
| `--output` | No | `--folder` | (`extract`) Output folder for CSV/XLSX results. |
| `--clustering` | No | `kmeans` | Color clustering method: `kmeans`, `gmm`, or `meanshift`. |
| `--clusters` | No | `3` | Number of clusters for `kmeans` or `gmm`. |
| `--auto-estimate` | No | off | (`meanshift` only) Auto-estimate bandwidth from data using `--quantile`. |
| `--quantile` | No | `0.3` | (`meanshift` + `--auto-estimate`) Quantile for bandwidth estimation. |
| `--bandwidth` | No | `1.0` | (`meanshift`, manual) Fixed bandwidth value. |

**Examples**

Analyze a single pair:

```bat
python -m GRIME_AI.main roi ^
  --folder "D:\roi\pecos" ^
  --mode analyze ^
  --image "2024-06-01.jpg"
```

Batch-extract features for every pair, with GMM clustering:

```bat
python -m GRIME_AI.main roi ^
  --folder "D:\roi\pecos" ^
  --mode extract ^
  --output "D:\roi\pecos\results" ^
  --clustering gmm --clusters 4
```

## colorseg

Run Color Segmentation feature extraction headless. This is the same extraction as **Build Feature File** in the Color Segmentation dialog, and it writes the same pair of output files: `TrainingData_<YYYYMMDD_HHMMSS>.csv` and `TrainingData_<YYYYMMDD_HHMMSS>.xlsx`.

Features are measured over the whole image, over a region, or both. A region can be defined two ways:

- **Fixed ROIs** (`--rois`), from an **ROI_Masks (COCO 1.0)** file exported by the dialog's *Export ROI Masks* button. The same ROIs apply to every image, so a GUI session defines them once and any number of batch runs reuse them. Each ROI keeps its name, shape (rectangle, polygon, or free-form), and geometry.
- **Per-image masks** (`--masks`), one mask file per image. Use this when the region changes from image to image, for example a water surface whose extent varies with stage. See [Per-image masks](#per-image-masks).

Either way, only pixels inside the region are measured, texture included.

**Usage**

```bat
python -m GRIME_AI.main colorseg --folder <dir> [options]
```

**Arguments**

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--folder` | Yes | — | Folder containing the images to analyze. |
| `--recursive` | No | off | Include images in sub-folders. |
| `--rois <file>` | Only when fixed ROIs are used | — | ROI_Masks (COCO 1.0) JSON file holding fixed ROIs used for every image. Mutually exclusive with `--masks`. |
| `--masks <dir>` | Only when per-image masks are used | — | Folder of per-image masks. Mutually exclusive with `--rois`. |
| `--mask-name <name>` | With `--masks` | — | Column prefix for the masked region, for example `water`. |
| `--mask-value <N>` | No | — | Class index to select in a class-index mask. Omit for a binary mask. |
| `--region` | No | `both` with `--rois` or `--masks`, else `whole` | Which regions to measure: `whole`, `roi`, or `both`. `roi` means the fixed ROIs or the per-image mask, whichever was given. Mirrors **Region Select** in the dialog. |
| `--features` | No | `intensity,entropy,hsv` | Comma-separated list of `intensity`, `entropy`, `hsv`. `all` and `none` are also accepted. |
| `--texture` | No | `none` | Comma-separated list of `glcm`, `gabor`, `lbp`, `wavelet`, `fourier`. `all` and `none` are also accepted. |
| `--greenness` | No | `all` | Comma-separated list of `gcc`, `gli`, `ndvi`, `exg`, `rgi`. `all` and `none` are also accepted. |
| `--clusters` | No | `4` | Number of dominant HSV color clusters, applied to the whole image and to every region. |
| `--output` | No | `--folder` | Output folder for the CSV/XLSX feature files. Created if it does not exist. |

Texture is off by default because it is the slowest part of the run. Listing any method with `--texture` turns it on.

### Per-image masks

`--masks` points at a folder holding one mask per image. The folder is not searched recursively.

| Item | Rule |
| --- | --- |
| Filename | The image filename with `_mask` appended, so `PBT_20240601_1200.jpg` pairs with `PBT_20240601_1200_mask.png`. `.png`, `.jpg`, `.jpeg`, `.tif`, `.tiff`, and `.bmp` are accepted. |
| Polarity (binary) | Every non-zero pixel is **inside** the region; zero is outside. This is the computer-vision convention: white marks the region of interest. Note that PhenoCam masks are the opposite and would need inverting first. |
| Polarity (class index) | With `--mask-value N`, only pixels **equal to N** are inside. Use this for label images that encode several classes in one file, for example 1 = water, 2 = sandbar. |
| Bit depth and channels | Any. Color masks are converted to grayscale before the rule above is applied. |
| Dimensions | The mask must match its image exactly. |
| Region name | `--mask-name` sets the column prefix, so `--mask-name water` produces `water: Intensity`, `water: GCC`, and so on. |

**Area columns.** A per-image mask adds two columns the fixed-ROI path does not have:

| Column | Meaning |
| --- | --- |
| `<name>: Area_px` | Number of pixels inside the mask. |
| `<name>: Area_frac` | That count as a fraction (0–1) of the whole image. |

The masked area changes from image to image, and that change alone shifts texture statistics and cluster coverage. Record these columns alongside any comparison of whole-image and masked features.

**When a mask cannot be used.** The image keeps its row and every masked column is written as `-999`, so a time series stays aligned. The console names the image and the reason:

```
[feature-export] PBT_20240601_1200.jpg: no mask file 'PBT_20240601_1200_mask.*'; writing -999.
[feature-export] PBT_20240601_1230.jpg: mask is empty; writing -999.
[feature-export] PBT_20240601_1300.jpg: mask is 800x600, image is 1600x1200; writing -999.
```

A mask holding fewer pixels than the cluster count requires is reported the same way.

### Output

Both files hold the same values; the XLSX splits them across sheets for readability.

| Sheet | Contents |
| --- | --- |
| `Whole Image` | Every whole-image feature: intensity, entropy, texture scalars, greenness indices, and the HSV clusters with their coverage. |
| `ROI Features` | Intensity and entropy per region, plus the area columns for a per-image mask. |
| `ROI Texture` | Texture scalars per region. |
| `ROI Greenness` | Greenness indices per region. |
| `ROI Colors` | HSV clusters and coverage per region. |

Sheets with no columns are omitted, so a `--region whole` run produces only the `Whole Image` sheet. Every sheet begins with Image (a link to the file), Date, and Time, with one row per image, and a gray separator column divides each region. The CSV carries the same columns in one wide row per image, with a blank column between regions.

Notes on the values:

- **Hue** is reported on the 0–360 color-space scale, not OpenCV's internal 0–180.
- **Coverage** is the fraction (0–1) of that region's pixels belonging to each color cluster; clusters are ordered largest first.
- **Texture scalars** are one value per method, computed on a grayscale copy whose longest side is reduced to 512 px. Pixels outside an ROI never contribute.
- **`-999`** marks a value that could not be computed, for example an ROI that falls outside an image, a mask that could not be used, or a region too small for a texture method.

### Performance

Images are processed in parallel across CPU cores, with one process per core minus one. If the parallel path cannot start, the run falls back to a serial pass and says so. Progress is printed to the console, so no display is required.

### Errors and warnings

The command exits with status `1` when the folder does not exist, no images are found, both `--rois` and `--masks` are given, neither is given while a region is requested, the mask folder does not exist, `--mask-name` is missing with `--masks`, the ROI file cannot be read, or an option lists an unknown value (the message names the valid choices).

A warning is printed, and the run continues, when the ROI file was built for a different image size than the first image, since the ROI coordinates may not line up. Per-image mask problems are reported per image, as described above, and never stop the run.

**Examples**

Whole-image features only, with all greenness indices:

```bat
python -m GRIME_AI.main colorseg ^
  --folder "D:\images\pecos" ^
  --output "D:\results\pecos"
```

Whole image and ROIs, with three texture methods:

```bat
python -m GRIME_AI.main colorseg ^
  --folder "D:\images\pecos" ^
  --rois "D:\images\pecos\ROI_Masks_20260916_101530.json" ^
  --texture glcm,lbp,wavelet ^
  --clusters 5 ^
  --output "D:\results\pecos"
```

ROIs only, intensity and entropy, no greenness, recursing sub-folders:

```bat
python -m GRIME_AI.main colorseg ^
  --folder "D:\images\pecos" ^
  --recursive ^
  --rois "D:\images\pecos\ROI_Masks_20260916_101530.json" ^
  --region roi ^
  --features intensity,entropy ^
  --greenness none
```

Per-image binary masks, whole image and masked region side by side:

```bat
python -m GRIME_AI.main colorseg ^
  --folder "D:\images\pecos" ^
  --masks "D:\results\pecos\masks" ^
  --mask-name water ^
  --texture glcm ^
  --output "D:\results\pecos"
```

Per-image class-index masks, measuring class 2 only:

```bat
python -m GRIME_AI.main colorseg ^
  --folder "D:\images\pecos" ^
  --masks "D:\results\pecos\labels" ^
  --mask-name sandbar ^
  --mask-value 2 ^
  --region roi
```

## Site Config Editor (standalone)

The site config editor is a **standalone script**, not a `main.py` subcommand. It edits a site config JSON in place (a partial merge — only the flags you pass are changed) or opens a GUI. It lives under `GRIME_AI/utils/`.

It covers three things: training **parameters**, the training **datasets**, and the training **label**.

> **Note on flag names.** The editor writes the same config keys the `train` subcommand reads, but a few flags are spelled differently between the two tools. Most notably, the editor's `--overlay-samples` sets the same `validation_overlay_samples` key that `train` exposes as `--validation-overlay-samples`. The editor does not currently expose the overlay mode or interval; set those in `train` or edit the config directly.

**Usage**

```bat
# inspect
python GRIME_AI_site_config.py <path> --show

# edit parameters on the command line
python GRIME_AI_site_config.py <path> --lr 0.003 --weight-decay 0.01
python GRIME_AI_site_config.py <path> --lr 0.003 --lr 0.001   # learning-rate sweep

# open the graphical editor
python GRIME_AI_site_config.py --gui
python GRIME_AI_site_config.py            # no args -> GUI
```

The positional path is optional; when omitted the editor uses the site config in the GRIME AI settings folder. It may also be given as `--config`.

### Parameters

| Option | Config key | Description |
| --- | --- | --- |
| `--site-name` | `siteName` | Site name. |
| `--lr` | `learningRates` | Learning rate; repeat for a sweep. |
| `--weight-decay` | `weight_decay` | Weight decay. |
| `--epochs` | `number_of_epochs` | Number of epochs. |
| `--batch-size` | `batch_size` | Batch size. |
| `--optimizer` | `optimizer` | Optimizer name (e.g. Adam, AdamW, SGD). |
| `--loss` | `loss_function` | Loss function name (e.g. IOU, BCE + Dice + Score). |
| `--patience` | `patience` | Early-stopping patience, in epochs. |
| `--early-stopping` | `early_stopping` | Enable early stopping (`true`/`false`). |
| `--save-freq` | `save_model_frequency` | Checkpoint save frequency, in epochs. |
| `--val-freq` | `validation_frequency` | Validation frequency, in epochs. |
| `--device` | `device` | Device (`gpu`/`cpu`). |
| `--train-split` | `train_split` | Training fraction, 0–1. |
| `--val-split` | `val_split` | Validation fraction, 0–1. |
| `--link` / `--unlink` | `split_linked` | Mark the train/val split as linked (complementary) or independent. |
| `--blob-radius` | `blob_filter_radius` | Blob-filter radius fraction. |
| `--blob-mode` | `blob_radius_mode` | Blob radius mode: `Computed` or `Manual`. |
| `--num-clusters` | `num_clusters` | Number of clusters. |
| `--overlay-samples` | `validation_overlay_samples` | Validation overlay sample count. Same key as `train --validation-overlay-samples`. |
| `--yolo-weights` | `yolo_base_weights` | YOLO base-weights filename. |
| `--use-lora` | `use_lora` | Enable LoRA (`true`/`false`). |
| `--lora-rank` | `lora_rank` | LoRA rank. |
| `--lora-alpha` | `lora_alpha` | LoRA alpha. |
| `--lora-dropout` | `lora_dropout` | LoRA dropout. |
| `--lora-bias` | `lora_bias` | LoRA bias mode (`none`/`all`/`lora_only`). |

The train/validation split is validated so it can never exceed 100%.

### Training datasets

A valid training dataset is a folder containing an `instances_default.json` annotation file together with every image that file references — the same rule the Training tab applies. The editor recurses a root folder, classifies every subfolder, and reports any folder whose annotations are incomplete (images listed in the JSON but missing from disk, or annotations whose `image_id` has no matching image).

| Option | Description |
| --- | --- |
| `--images-root <dir>` | Root folder to recurse for training datasets. Sets `segmentation_images_path`. |
| `--scan` | Rescan the images root and refresh `available_folders`. |
| `--list-folders` | Print the datasets found under the images root, with image counts and categories, then exit. |
| `--select <folder>` | Add a folder (relative to the images root) to `selected_folders`. Repeatable. |
| `--select-all` | Select every valid dataset found under the images root. |
| `--deselect <folder>` | Remove a folder from `selected_folders`. Repeatable. |
| `--clear-selection` | Empty `selected_folders`. |

**Example**

```bat
python GRIME_AI_site_config.py site_config.json ^
  --images-root "D:\sites" --list-folders

python GRIME_AI_site_config.py site_config.json ^
  --select "Pecos\2023" --select "Pecos\2024"
```

Selecting folders also writes the `Path` section (`directoryPaths.folders` and `directoryPaths.annotations`) that the trainer consumes.

**Canonical dataset.** `selected_folders` is stored in selection order, and the **first entry is the canonical dataset**. Every other selected folder is compared against it; if the first is removed, the next in the list inherits the role. This matches the Training tab's behavior.

### Training label

The training label is the annotation category the model is trained against. It is stored as `train_model.TRAINING_CATEGORIES` in the form `[{"label_id": "1", "label_name": "water"}]`.

| Option | Description |
| --- | --- |
| `--list-labels` | Print the annotation categories across the selected folders — with per-folder coverage and a consistency report against the canonical dataset — then exit. |
| `--label <label>` | Set the training category. Accepts `'id - name'`, a bare name (case-insensitive), or a bare id. |

**Example**

```bat
python GRIME_AI_site_config.py site_config.json --list-labels
python GRIME_AI_site_config.py site_config.json --label water
python GRIME_AI_site_config.py site_config.json --label "2 - sandbar"
```

`--list-labels` reports each category's coverage (`2/3 folder(s)`) and flags ID/name collisions — for example the same category name carrying different IDs in different annotation files, which would otherwise train on a category present in only part of the data.

### Graphical editor

`--gui` (or no arguments) opens a two-column dialog.

**Left column — training datasets**

- Root folder with a **Browse…** button; committing a new root rescans it.
- **Available Training Folders** — every valid dataset found under the root, sorted, with image count and category labels beneath each entry.
- **Rescan / Add / Add All / Remove / Remove All** — double-clicking an entry also moves it.
- **Selected Training Folders** — kept in selection order, since the first entry is canonical. Entries are colored against that canonical dataset:

  | Appearance | Meaning |
  | --- | --- |
  | ★ prefix, black | The canonical dataset. |
  | Black | Category schema matches the canonical exactly. |
  | Dark yellow | Subset of the canonical — missing categories, but no conflicts. |
  | Red | Conflicts with the canonical: a label ID or name disagrees. Offending label rows are shown in red and the entry expands. |

- **Training label** — a drop-down of the categories found across the selected folders, with a status line reporting the canonical dataset, coverage gaps, and any conflicts.

**Right column — training parameters**

All parameters from the table above, in a scrolling form.

**Save / Save As… / Close** write `segmentation_images_path`, `available_folders`, `selected_folders`, the `Path` section, `train_model.TRAINING_CATEGORIES`, and the parameter values. Saving warns if no folders are selected, if no label is selected, or if a selected folder's annotation file has gone missing.

### SAM2-only restrictions in the GUI

SAM2 is currently the only supported training model, so in the graphical editor:

- **`yolo_base_weights` and all LoRA fields are shown but disabled.** Their existing values remain visible and are written back unchanged — nothing is silently dropped from a config that already has them.
- **Use LoRA is forced off** on load and saves as `false`, whatever the file contained.
- **Blob radius mode is normalized to `Computed`** on load.

These restrictions apply to the GUI only. The command-line flags (`--use-lora`, `--lora-rank`, `--yolo-weights`, `--blob-mode Manual`, and so on) still accept and write these values, so a config can be prepared for SegFormer or YOLO from the CLI.
