* [247-pickling](https://github.com/hassonlab/247-pickling/releases/tag/whisper-paper)
  * `link-data`
  * `create-pickle` for each patient
  * `generate-embeddings` for each patient and model
    * `EMB_TYPE := openai/whisper-tiny.en`, `CNXT_LEN := 1`, `MDL_TYPE := en-only`, `SHUFFLE_AUDIO := none`, `SHUFFLE_WORDS := none`
    * `EMB_TYPE := openai/whisper-tiny.en`, `CNXT_LEN := 1`, `MDL_TYPE := de-only`, `SHUFFLE_AUDIO := none`, `SHUFFLE_WORDS := none`
    * `EMB_TYPE := gpt2`, `CNXT_LEN := 130` (30s divided by mean word length)
    * `EMB_TYPE := gpt2`, `CNXT_LEN := 70` (Actual mean number of words for all 30s chunks. Tried this for stricter comparison but not used)
  * `concatenate-embeddings` for each patient and model

* [247-encoding](https://github.com/hassonlab/247-encoding/releases/tag/whisper-paper)
  * `link-data`
  * `run-encoding` for each patient and model
    * `LAGS := {-10000..10000..25}`, `EMB := whisper-tiny.en-encoder`, `ALIGN_WITH := `, `CNXT_LEN := 1`,`LAYER_IDX := 4`, `DM := lag10k-25-all`, `WR := all_folds`
    * `LAGS := {-10000..10000..25}`, `EMB := whisper-tiny.en-decoder`, `ALIGN_WITH := `, `CNXT_LEN := 1`,`LAYER_IDX := 3`, `DM := lag10k-25-all`, `WR := all_folds`
    * `LAGS := {-10000..10000..25}`, `EMB := whisper-tiny.en-decoder`, `ALIGN_WITH := `, `CNXT_LEN := 1`,`LAYER_IDX := 4`, `DM := lag10k-25-all`, `WR := all_folds` (supplementary)
    * `LAGS := {-10000..10000..25}`, `EMB := gpt2`, `ALIGN_WITH := `, `CNXT_LEN := 1024`,`LAYER_IDX := 8`, `DM := lag10k-25-all`, `WR := all_folds` (supplementary)

* 247-plotting [update this repo], notebooks for reproducing; link-data; aggregate significant electrode lists [enc, dec, enc/dec, prod/comp]; *paper-figures.ipynb* with bobbi brain plots; add misc statistics we mention in paper

- clean this doc up
- **tag git version** when final notebook reproduces current results
- double check environment versions
- merge dev branches in 247-encoding

file directory of these:
- electrode MNI coordinate files
- audio files per convo
- preprocessed ECoG, etc.

TODO
- converting preprocessing pipeline to python