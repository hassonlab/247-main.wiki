The following lists the repository code version and commands needed to reproduce results.
We use `Makefile`s to consolidate shell commands and configuration that execute python programs. The configurable parameters for each command is listed at the beginning of the file. Do not change any arguments unless specified below. These three main steps need to be run sequentially.

* [247-pickling](https://github.com/hassonlab/247-pickling/tree/whisper-paper-0)
  * `link-data` (only need to run once for set-up)
  * run `create-pickle` for each subject (625, 676, 7170, 798)
  * `generate-embeddings` for each subject and model
    * `EMB_TYPE := openai/whisper-tiny.en`, `CNXT_LEN := 1`, `MDL_TYPE := en-only`
    * `EMB_TYPE := openai/whisper-tiny.en`, `CNXT_LEN := 1`, `MDL_TYPE := de-only`
    * `EMB_TYPE := gpt2`, `CNXT_LEN := 130` (30s divided by mean word length)
  * `concatenate-embeddings` for each subject and model (to aggregate embeddings from all conversation into one pickle)

* [247-encoding](https://github.com/hassonlab/247-encoding/tree/whisper-paper-0)
  * `link-data` (only need to run once for set-up)
  * `run-encoding` for each subject and model (will run for all electrodes)
    * `EMB := whisper-tiny.en-encoder`, `CNXT_LEN := 1`,`LAYER_IDX := 4`
    * `EMB := whisper-tiny.en-decoder`, `CNXT_LEN := 1`,`LAYER_IDX := 3`
    * `EMB := whisper-tiny.en-decoder`, `CNXT_LEN := 1`,`LAYER_IDX := 4` (for supplementary)
    * `EMB := gpt2`, `CNXT_LEN := 130`,`LAYER_IDX := 8` (for supplementary)

* [247-plotting](https://github.com/hassonlab/247-plotting/tree/whisper-paper-0)
  * `link-data` (only need to run once during set-up) or `sync-data` if need to update new sig-lists
  * `emb-class` to create t-SNE and classifier results
    * `LAYER_IDX := -1`, `AGGR_TYPE := ave`
  * `emb-class-layers` to create t-SNE and classifier results for all layers
    * `LAYER_IDX := $(shell seq 0 4)`, `AGGR_TYPE := ave`
  * Follow along with `tfspaper_whisper.ipynb` to produce figures in main and supplementary

Main files used for analyses
- `tfsenc_main.py`
- `tfemb_main.py`
- `tfspaper_whisper.ipynb`

Misc:
- [`env.yml`](https://github.com/hassonlab/247-main/blob/main/env.yml)