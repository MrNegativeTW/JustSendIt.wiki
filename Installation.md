## Requirements
- Windows, macOS, Linux
- Python 3
- Virtual Env
- Google Cloud Platform with **Billing** enabled 
  - App Engine
  - Cloud Datastore
  - Cloud Storage

## Setting up GCP


Finally, get your [Google Application Credentials](https://cloud.google.com/docs/authentication/getting-started#cloud-console), which will look like this `CloudComputing-83d324f326ef.json`.


## Setting up local dev env
**Note: You will need `PowerShell` or `Terminal` in this step.**<br>
1. Clone from GitHub.

2. Navigate to where repo is

3. Create virtual env then activate
```
.\env\Scripts\Activate.ps1
```

4. Install requires module
```
pip install -r requirements.txt
```

5. Specify GOOGLE_APPLICATION_CREDENTIALS
```
$env:GOOGLE_APPLICATION_CREDENTIALS="C:\Users\Trevor\Documents\GitLab\CloudComputeFinalProject\CloudComputing-83d324f326ef.json"
```

## Modify Source Code
Change these settings base on your GCP settings.
- Bucket
```
bucket = client.get_bucket("YOUR_NAME_HERE.appspot.com")
```


## Deploy to GCP
`gcloud app deploy`
Done.