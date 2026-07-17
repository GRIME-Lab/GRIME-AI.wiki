# Command Line Interface (CLI)

GRIME AI exposes several subcommands through its command-line interface. Run them from the `src` folder as a module so the `GRIME_AI` package resolves:

```bat
python -m GRIME_AI.main <command> [options]
```

This page documents two commands: [`segment`](#segment) and [`train`](#train).

## Segment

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

## Train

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
