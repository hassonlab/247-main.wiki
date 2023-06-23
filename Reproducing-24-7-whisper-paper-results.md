Note: For all `Makefile` commands, don't change any arguments unless specified

* [247-pickling](https://github.com/hassonlab/247-pickling/tree/whisper-paper-0)
  * `link-data`
  * `create-pickle` for each patient
  * `generate-embeddings` for each patient and model
    * `EMB_TYPE := openai/whisper-tiny.en`, `CNXT_LEN := 1`, `MDL_TYPE := en-only`
    * `EMB_TYPE := openai/whisper-tiny.en`, `CNXT_LEN := 1`, `MDL_TYPE := de-only`
    * `EMB_TYPE := gpt2`, `CNXT_LEN := 130` (30s divided by mean word length)
    * `EMB_TYPE := gpt2`, `CNXT_LEN := 70` (Actual mean number of words for all 30s chunks. Tried this for stricter comparison but not used)
  * `concatenate-embeddings` for each patient and model

* [247-encoding](https://github.com/hassonlab/247-encoding/tree/whisper-paper-0)
  * `link-data`
  * `run-encoding` for each patient and model
    * `EMB := whisper-tiny.en-encoder`, `CNXT_LEN := 1`,`LAYER_IDX := 4`
    * `EMB := whisper-tiny.en-decoder`, `CNXT_LEN := 1`,`LAYER_IDX := 3`
    * `EMB := whisper-tiny.en-decoder`, `CNXT_LEN := 1`,`LAYER_IDX := 4` (for supplementary)
    * `EMB := gpt2`, `CNXT_LEN := 130`,`LAYER_IDX := 8` (for supplementary)

* [247-plotting](https://github.com/hassonlab/247-plotting/tree/whisper-paper-0), notebooks for reproducing; link-data; aggregate significant electrode lists [enc, dec, enc/dec, prod/comp]; *paper-figures.ipynb* with bobbi brain plots; add misc statistics we mention in paper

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