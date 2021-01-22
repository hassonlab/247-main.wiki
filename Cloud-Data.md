Pickles are uploaded to GSC at

- https://console.cloud.google.com/storage/browser/247-podcast-data 
- `gs://247-podcast-data` if using `gsutil`

## Install gsutil

Instructions based on the [official docs](https://cloud.google.com/sdk/docs/quickstart).

1. Change directory to where you want this installed

```cd```

2. Download the software archive
```
curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-sdk-324.0.0-linux-x86_64.tar.gz
```

3. Extract archive
```
tar xf google-cloud-sdk*.tar.gz
```

4. Add the tools to your path (press enter through the prompts)

```
google-cloud-sdk/install.sh
```

5. Restart terminal and relogin. If you're using tmux, you should do `. /.bashrc` in any windows you want to access the new commands

6. Authenticate your account by following the prompts: click on the URL and submit the verification code

If you see the `eeg-247` as a project, then select it. Otherwise type `n` to not create a new project.

```
gcloud init
```

7. Verify you can access the bucket, and you don't get any errors

```
gsutil ls gs://247-podcast-data
```