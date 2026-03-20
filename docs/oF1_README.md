# oF1 Computation - Overnight Processing

This directory contains scripts to automatically compute oF1 scores for all ablation study models.

## Quick Start

1. **Run pre-flight check:**
   ```bash
   ./preflight_check.sh
   ```

2. **Start overnight processing:**
   ```bash
   nohup ./run_oF1_overnight.sh > run_output.log 2>&1 &
   ```

3. **Monitor progress (in another terminal):**
   ```bash
   watch -n 60 ./monitor_oF1_progress.sh
   ```

## What the Scripts Do

### `run_oF1_overnight.sh`
- Runs pre-flight checks
- Generates predictions for all 13 models (~1-2 hours)
- Computes oF1 scores for all models (~2-4 hours)
- Total runtime: 3-6 hours

### `generate_predictions_for_oF1.py`
- Loads each trained model
- Generates predictions on validation set (~1026 images per model)
- Saves predictions as .npy files in `predictions/` directory

### `compute_oF1_all_models.py`
- Computes oF1 scores using Hungarian matching algorithm
- Tests multiple IoU thresholds (0.5 to 1.0)
- Generates comparison plots and CSV results

## Output Files

- `predictions/` - Model predictions (organized by model name)
- `oF1_results/all_models_oF1_scores.csv` - oF1 scores for all models
- `oF1_results/oF1_comparison_all_models.png` - Comparison plot
- `run_output.log` - Complete processing log

## Recovery from Failures

If the process fails partway through:

1. **If prediction generation failed:**
   ```bash
   python3 generate_predictions_for_oF1.py
   ```

2. **If oF1 computation failed:**
   ```bash
   python3 compute_oF1_all_models.py
   ```

3. **Resume overnight processing:**
   ```bash
   ./run_oF1_overnight.sh
   ```

## System Requirements

- Python 3.12+ with TensorFlow 2.20+
- 16GB RAM recommended
- 10GB free disk space
- GPU recommended but not required

## Troubleshooting

- Check `run_output.log` for detailed error messages
- Use `./monitor_oF1_progress.sh` to check current status
- Ensure virtual environment is activated: `source ../.venv/bin/activate`
- All paths are now relative to the script directory