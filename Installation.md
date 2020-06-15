<h4 align="center">
This page will guide you through the basic installation.
</h4>

<p align="center">
  <a href="#Setup-Google-Cloud-Platform">Setup GCP</a> •
  <a href="#Setup-local-environment">Setup local env</a> •
  <a href="#Modify-Source-Code">Modify Source Code</a> •
  <a href="#Local-machine-test">Local machine test</a> •
  <a href="#Deploy">Deploy</a> •
  <a href="#Result"> Result </a>
</p>

## Requirements
- [Cloud SDK](https://cloud.google.com/sdk/docs/downloads-versioned-archives)
- PowerShell(**NOT CMD**) or regular terminal
- Python 3.7 Above
- Virtual Env
- Google Cloud Platform with **Billing** enabled 
  - App Engine
  - Cloud Datastore
  - Cloud Storage

## Setup Google Cloud Platform

### App Engine
// TODO

### Cloud Storage
Create your bucket from [Google Cloud Storage Console](https://console.cloud.google.com/storage/create-bucket)
<br>
<a target="_blank" href="https://imgur.com/tFckmjA">
<img src="https://imgur.com/kFBgwIt.png" width="512">
</a>


### Get Credentials
Get your Credentials from [Google Application Credentials](https://cloud.google.com/docs/authentication/getting-started#cloud-console), which will look like this `CloudComputing-83d324f326ef.json` in my case.


## Setup local environment
1. Clone from GitHub.
2. Navigate to where repo is
```
git clone https://github.com/MrNegativeTW/JustSendIt.git
cd /PATH/TO/REPO
```

3. Create virtual env then activate
```
// PowerShell
> virtualenv env
> .\env\Scripts\Activate.ps1

// macOS Terminal
$ virtualenv env
$ source /env/bin/activate
```

4. Install modules
```
pip install -r requirements.txt
```

5. Specify GOOGLE_APPLICATION_CREDENTIALS
```
// PowerShell
> $env:GOOGLE_APPLICATION_CREDENTIALS="C:\PATH\TO\CREDENTIALS.json"

// macOS Terminal
$ export GOOGLE_APPLICATION_CREDENTIALS="/PATH/TO/CREDENTIALS.json"
```

## Modify Source Code
Change Bucket's name depends on your setting.
```
bucket = client.get_bucket("YOUR_BUCKET_NAME_HERE.appspot.com")
```

## Local machine test
```
// PowerShell
> python .\main.py

// macOS Terminal
$ python3 main.py
```
## Deploy
```
gcloud app deploy
```

## Result
![ScreenShot](https://imgur.com/n6aXq0e.png)