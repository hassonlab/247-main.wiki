* 247-pickling, dev branch + *tag*, (Makefile) link-data; create-pickle; generate-embeddings (gpt2 (12-layer version), whisper (tiny.en) enc/dec); concatenate-embeddings; all 4 subjects, all conversations

* 247-encoding, dev_whisper currently branch + *tag*. link-data; run-encoding [per subject all conversation, all electrodes, all model];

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