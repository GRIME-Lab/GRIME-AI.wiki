<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Command Line Interface (CLI)</h1>
<p>GRIME AI exposes several subcommands through its command-line interface. Run them from the <code>src</code> folder as a module so the <code>GRIME_AI</code> package resolves:</p>
<pre><code class="language-bat">python -m GRIME_AI.main &lt;command&gt; [options]
</code></pre>
<p><strong>Commands</strong></p>
<ul>
<li><a href="https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#triage"><code>triage</code></a> — image quality control (brightness, blur, rotation)</li>
<li><a href="https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#slice"><code>slice</code></a> — extract a horizontal slice band from each image</li>
<li><a href="https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#coco"><code>coco</code></a> — build a COCO annotation file from images and masks</li>
<li><a href="https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#segment"><code>segment</code></a> — run inference with a trained model</li>
<li><a href="https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#train"><code>train</code></a> — train / fine-tune a model from a site config (headless)</li>
<li><a href="https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#roi"><code>roi</code></a> — ROI feature extraction on image/mask pairs</li>
<li><a href="https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#site-config-editor-standalone">Site Config Editor</a> — standalone config script (not a <code>main.py</code> subcommand)</li>
</ul>
<h2>triage</h2>
<p>Screen a folder of images for quality problems: brightness out of range, blur, and (optionally) rotation relative to a reference image. Flagged images can be moved to a subfolder and a report generated.</p>
<p><strong>Usage</strong></p>
<pre><code class="language-bat">python -m GRIME_AI.main triage --folder &lt;dir&gt; [options]
</code></pre>
<p><strong>Arguments</strong></p>

Option | Required | Default | Description
-- | -- | -- | --
-f, --folder | Yes | — | Folder of images to process.
-m, --min | No | 65.0 | Minimum brightness.
-x, --max | No | 180.0 | Maximum brightness.
-b, --blurthreshold | No | 17.5 | Blur threshold for the FFT check.
-s, --shift | No | 60 | FFT shift size for blur estimation.
-a, --alignment | No | False | Correct rotated images.
-d, --delta | No | 0.25 | Rotation tolerance for over/under-rotation.
-i, --image | No | — | Image used as ground truth for the rotation angle.
-p, --poly | No | False | Save polyline images.
-r, --report | No | True | Generate a report.
-v, --move | No | True | Move flagged images to a subfolder.


</li>
<li>
<p><strong>Training label</strong> — a drop-down of the categories found across the selected folders, with a status line reporting the canonical dataset, coverage gaps, and any conflicts.</p>
</li>
</ul>
<p><strong>Right column — training parameters</strong></p>
<p>All parameters from the table above, in a scrolling form.</p>
<p><strong>Save / Save As… / Close</strong> write <code>segmentation_images_path</code>, <code>available_folders</code>, <code>selected_folders</code>, the <code>Path</code> section, <code>train_model.TRAINING_CATEGORIES</code>, and the parameter values. Saving warns if no folders are selected, if no label is selected, or if a selected folder's annotation file has gone missing.</p>
<h3>SAM2-only restrictions in the GUI</h3>
<p>SAM2 is currently the only supported training model, so in the graphical editor:</p>
<ul>
<li><strong><code>yolo_base_weights</code> and all LoRA fields are shown but disabled.</strong> Their existing values remain visible and are written back unchanged — nothing is silently dropped from a config that already has them.</li>
<li><strong>Use LoRA is forced off</strong> on load and saves as <code>false</code>, whatever the file contained.</li>
<li><strong>Blob radius mode is normalized to <code>Computed</code></strong> on load.</li>
</ul>
<p>These restrictions apply to the GUI only. The command-line flags (<code>--use-lora</code>, <code>--lora-rank</code>, <code>--yolo-weights</code>, <code>--blob-mode Manual</code>, and so on) still accept and write these values, so a config can be prepared for SegFormer or YOLO from the CLI.</p></body></html><!--EndFragment-->
</body>
</html># Command Line Interface (CLI)

GRIME AI exposes several subcommands through its command-line interface. Run them from the `src` folder as a module so the `GRIME_AI` package resolves:

```bat
python -m GRIME_AI.main <command> [options]
```

**Commands**

- [`[triage](https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#triage)`](#triage) — image quality control (brightness, blur, rotation)
- [`[slice](https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#slice)`](#slice) — extract a horizontal slice band from each image
- [`[coco](https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#coco)`](#coco) — build a COCO annotation file from images and masks
- [`[segment](https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#segment)`](#segment) — run inference with a [train](https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#train)ed model
- [`train`](#train) — train / fine-tune a model from a site config (headless)
- [`[roi](https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#roi)`](#roi) — ROI feature extraction on image/mask pairs
- [[Site Config Editor](https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#site-config-editor-standalone)](#site-config-editor-standalone) — standalone config script (not a `main.py` subcommand)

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

Train or fine-tune a model from a site configuration, headless. Hyperparameters (learning-rate sweep, epochs, optimizer, splits, hold-out seasons, and so on) and the dataset selection are read from the site config JSON. The training label may also come from the config, or be overridden on the command line with `--label`.

**Usage**

```bat
python -m GRIME_AI.main train --config <site_config.json> --mode <sam2|segformer> [--label <label>]
```

**Arguments**

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `--config` | Yes | — | Path to a `site_config.json` (as produced by the Training tab or the Site Config editor). |
| `--mode` | Yes | — | Model type to train: `sam2` or `segformer`. |
| `--label` | No | config value | Training category to train against, overriding `train_model.TRAINING_CATEGORIES` in the config. Accepts `'id - name'`, a bare name, or a bare id. Required when the config does not already specify one. |

**About `--label`**

The label is resolved against the annotation files (`instances_default.json`) in the config's `selected_folders`, so only categories that actually exist in the selected datasets are accepted. Three forms are equivalent:

| Form | Example |
| --- | --- |
| Full `id - name` | `--label "1 - water"` |
| Bare name (case-insensitive) | `--label water` |
| Bare id | `--label 1` |

Resolution happens before the model is initialized, so an invalid label fails immediately rather than after setup. The command exits with status `1` and prints the available categories when:

- the label is not found in the selected datasets, or
- no `--label` is given **and** the config does not set `train_model.TRAINING_CATEGORIES`.

Use [`[--list-labels](https://claude.ai/chat/baa1c7de-5800-4665-8b56-21d86516222b#training-label)`](#training-label) on the Site Config Editor to see the valid categories for a config.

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

It covers three things: training **parameters**, the training **datasets**, and the training **label**.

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
| `--overlay-samples` | `validation_overlay_samples` | Validation overlay sample count. |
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