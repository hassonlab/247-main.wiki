Welcome to the 247-main wiki!

## Getting started

1. Install [gsutil](Cloud-Data).

2. [Generate](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key) your SSH keys, ([check](https://docs.github.com/en/github/authenticating-to-github/checking-for-existing-ssh-keys) if have a key already), then [add the key](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account) to your GitHub account. This is optional, but it saves you from having to type your password every time you do it, so I recommend setting it up at the very beginning.

3. Clone this repository:
```bash
cd /scratch/gpfs/$USER
git clone git@github.com:hassonlab/247-main.git
```
3. If you have a `~/.condarc` file, ensure it points to where it should. For example:
```
envs_dirs:
  - /scratch/gpfs/YOUR_USERNAME/conda-envs/
pkgs_dirs:
  - /scratch/gpfs/YOUR_USERNAME/conda-pkgs/
```

4. Configure your anaconda environment
```bash
cd 247-main
module load anaconda
conda env create -f env.yml
```
5. Activate your environment
```bash
conda activate 247-main
```