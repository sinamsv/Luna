# Luna

An open-source experiment in fine-tuning small coding models for agentic work.

## Status

Restarting. The earlier test model and dataset have been withdrawn.

## Notebooks

### `01_build_coderforge_slice.ipynb`

1. Reads [CoderForge-Preview](https://huggingface.co/datasets/togethercomputer/CoderForge-Preview)
   (`filtered_reward1` split) in streaming mode.
2. Keeps rows from permissively licensed repositories with short trajectories.
3. Samples 2,000 rows with a fixed seed.
4. Uploads them unmodified to `sinamsv00/Luna-CoderForge-dataset`,
   with a dataset card recording the source revision and filters.

To run it, open it in Google Colab and add a write `HF_TOKEN` to Colab Secrets.
No GPU is needed. The upload is private by default.

## Credits

CoderForge-Preview by Together AI (Ariyak et al., 2026). The source dataset
declares no dataset-level license; each row lists its source repository's license.
