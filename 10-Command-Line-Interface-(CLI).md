# Command Line Interface (CLI)

GRIME AI exposes several subcommands through its command-line interface. Run them from the `src` folder as a module so the `GRIME_AI` package resolves:

```bat
python -m GRIME_AI.main <command> [options]
```

**Commands**

- [`triage`](#triage) — image quality control (brightness, blur, rotation)
- [`slice`](#slice) — extract a horizontal slice band from each image
- [`coco`](#coco) — build a COCO annotation file from images and masks
- [`segment`](#segment) — run inference with a trained model
- [`train`](#train) — train / fine-tune a model from a site config (headless)
- [`roi`](#roi) — ROI feature extraction on image/mask pairs
- [Site Config Editor](#site-config-editor-standalone) — standalone config script (not a `main.py` subcommand)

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

Run inference with a trained GRIME AI model on a single image or a folder of images, writing masks and/or overlays to an output folder.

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
| `--output` | Yes | — | Output folder for results. |
| `--mode` | Yes | — | Segmentation model type: `sam2` or `segformer`. |
| `--category-id` | No | `1` | Label category ID to segment. |
| `--category-name` | No | `Vegetation` | Label category name. |
| `--model-cfg` | No | `sam2.1_hiera_l.yaml` | SAM2 model config YAML. |
| `--threshold` | No | `0.2` | Probability threshold for the SegFormer mask. |
| `--no-mask` | No | off | Skip saving the binary mask PNG. |
| `--no-copy` | No | off | Skip copying the original image into the output folder. |

**Examples**

Segment a single image with a SAM2 model:

```bat
python -m GRIME_AI.main segment ^
  --model "models\sam2\pecos_best.torch" ^
  --image "D:\images\pecos\2024-06-01.jpg" ^
  --output "D:\results\pecos" ^
  --mode sam2
```

Segment a whole folder with a SegFormer model at a custom threshold:

```bat
python -m GRIME_AI.main segment ^
  --model "models\segformer\pecos_best.torch" ^
  --folder "D:\images\pecos" ^
  --output "D:\results\pecos" ^
  --mode segformer ^
  --threshold 0.35
```

## train

Train or fine-tune a model from a site configuration, headless. All hyperparameters (learning-rate sweep, epochs, optimizer, splits, hold-out seasons, and so on) are read from the site config JSON, so the command itself takes only the config path and the model type.

**Usage**

```bat
python -m GRIME_AI.main train --config <site_config.json> --mode <sam2|segformer>
```

**Arguments**

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--config` | Yes | — | Path to a `site_config.json` (as produced by the Training tab or the Site Config editor). |
| `--mode` | Yes | — | Model type to train: `sam2` or `segformer`. |

**Examples**

Train a SAM2 model from a site config:

```bat
python -m GRIME_AI.main train ^
  --config "C:\Users\you\Documents\GRIME-AI\settings\site_config.json" ^
  --mode sam2
```

Train a SegFormer model from the same config:

```bat
python -m GRIME_AI.main train ^
  --config "C:\Users\you\Documents\GRIME-AI\settings\site_config.json" ^
  --mode segformer
```

## roi

Run ROI (region-of-interest) feature extraction on image/mask pairs. In `analyze` mode it prints metrics for a single pair; in `extract` mode it batches every pair in the folder and writes CSV/XLSX output.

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

## Site Config Editor (standalone)

The site config editor is a **standalone script**, not a `main.py` subcommand. It edits a site config JSON in place (a partial merge — only the flags you pass are changed) or opens a GUI. It lives under `GRIME_AI/utils/`.

**Usage**

```bat
# edit on the command line
python GRIME_AI_site_config.py <path> --lr 0.003 --weight-decay 0.01
python GRIME_AI_site_config.py <path> --lr 0.003 --lr 0.001   # learning-rate sweep
python GRIME_AI_site_config.py <path> --show

# open the graphical editor
python GRIME_AI_site_config.py --gui
```

Run `python GRIME_AI_site_config.py --help` for the full list of editable parameters (learning rate, weight decay, epochs, batch size, optimizer, loss, patience, early stopping, device, train/val split, LoRA settings, and more). The train/validation split is validated so it can never exceed 100%.
