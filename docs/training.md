# Training IDR-LM

Training the IDR-LM protein language model (BERT trained on IDRs only) and generating embeddings from the trained model.

```text id="7p64nl"
src/idr_diverge/IDR_LM_train/
```

## Requirements

Install lm_train_env environment

```bash id="ccjlwm"
conda env create -f envs/lm_train_env.yml
conda activate lm_train

cd idr_embed_diverge
pip install -e .
```


## Files

| File | Description |
|---|---|
| `scripts/run_train_idrlm.py` | Command-line interface for running IDR-LM training. |
| `src/IDR_train/train_idrlm.py` | Core model training implementation. |
| `configs/bert_config.json` | BERT model architecture definition. |
| `configs/idrlm_pretrain.yaml` | Training configuration specifying input/output paths and training hyperparameters. |
| `configs/idrlm_embed.py` | Embedding generation using a trained or randomly initialized IDR-LM model. |

## Inputs

- **Training sequences:** IDR amino acid sequences used for masked language model training, provided in fasta format.
- **Model configuration (`bert_config.json`):** JSON file defining the BERT model architecture, including the number of hidden layers, hidden size, and attention heads. Required when initializing a new model from scratch.
- **Model checkpoint (optional):** Path to an existing model checkpoint directory if continuing training from pretrained weights. If no checkpoint is provided, the model is randomly initialized using the model configuration. Checkpoint directory contains: trained model weights (model.safetensors), model configuration (config.json), generation configuration (generation_config.json), and training arguments (training_args.bin)

**Logging:** Training is configured to log to Weights & Biases. Configure the account, project, and run name, or disable that integration before running.

## Training Config

Example `idrlm_pretrain.yaml`:

```yaml id="s3i0v4"
# logging
wandb_project: idr_lm
wandb_run_name: run1

# paths
#train/test split randomly from training file
train_data_path: ../data/sequences/mobidb_idrs_27/mobi_idrs_30M.fasta
model_config_path: ../src/idr_diverge/IDR_LM_train/bert_config.json
resume_checkpoint_path: null #Optional: load weights from a previous training run instead of starting from scratch. Set to None to initialize a new model 
checkpoint_output_dir: ../res/model_checkpoints
final_model_dir: ../res/model_checkpoints/best
```

Paths are interpreted relative to the YAML config file.

## Training

Train the model using:

```bash id="bykgio"
python run_train_idrlm.py --config ../configs/idrlm_pretrain.yaml
```

## Outputs

Training writes model checkpoints and logs to `output_dir`.

Typical output:

```text id="xmd77t"
models/idr_lm/
├── checkpoint-1000/
├── checkpoint-2000/
├── config.json
├── pytorch_model.bin
├── tokenizer.json
└── trainer_state.json
```

If `load_best_model_at_end=True`, the final saved model will be the best checkpoint according to the selected evaluation metric.

## Generating Embeddings

After training, generate embeddings using:

```bash id="y8u0g5"
python idrlm_embed.py \
    --seq-input path/to/sequences.fasta \
    --model-path models/idr_lm/checkpoint-2000 \
    --output-name example_embeddings
```

To generate embeddings from a randomly initialized model instead of a trained checkpoint, omit `--model-path` or use the random initialization mode if implemented in your script.
