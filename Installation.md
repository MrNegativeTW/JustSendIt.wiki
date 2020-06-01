## Requirements
- Windows, macOS, Linux
- Python 3
- Virtual Env
- Google Cloud Platform with **Billing** enabled 
  - App Engine
  - Cloud Datastore
  - Cloud Storage

## Setting up GCP

// TODO

### Cloud Storage
Create your bucket from [Google Cloud Storage Console](https://console.cloud.google.com/storage/create-bucket)
<br>
<a target="_blank" href="https://imgur.com/tFckmjA">
<img src="https://imgur.com/tFckmjA.png" width="512">
</a>




<br><br>
Finally, get your [Google Application Credentials](https://cloud.google.com/docs/authentication/getting-started#cloud-console), which will look like this `CloudComputing-83d324f326ef.json` in my case.


## Setting up local dev env
**Note: You will need `PowerShell` or `Terminal` in this step.**<br>
1. Clone from GitHub.

2. Navigate to where repo is

3. Create virtual env then activate
```
// PowerShell
> .\env\Scripts\Activate.ps1

// macOS Terminal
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
bucket = client.get_bucket("YOUR_NAME_HERE.appspot.com")
```

## Testing on the local machine.
```
// PowerShell
> python .\main.py

// macOS Terminal
$ python3 main.py
```
## Deploy
```
`gcloud app deploy`
```

## Final Result