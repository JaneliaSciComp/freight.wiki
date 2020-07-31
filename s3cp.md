# s3cp.py
Upload files from local directories to AWS S3.
This program respects the AWS_PROFILE variable, or you can use the --profile parameter.

## Setup
You'll need to install the required libraries:

```bash
pip install -r requirements.txt
pip install dask[bag] --upgrade
```

## Usage
s3cp.py [OPTIONS] SOURCE_PATHS...

## Options
--bucket: S3 bucket **REQUIRED**

--workers: number of workers (defaults to 8)

--endswith: Optional suffix to filter local files

--version-tag: version tag **REQUIRED**

--stage-tag: stage tag **REQUIRED**

--developer-tag: developer tag **REQUIRED**

--project-tag: project tag **REQUIRED**

--description-tag: description tag **REQUIRED**

--profile: Optional - if selected, will use specified profile

--dryrun: Optional - if selected, will display file names, but not actually upload them to S3

## Examples
Test upload files from two local directories to the janelia-flylight-imagery-dev bucket:

`python3 s3cp.py ~/DEV/splitgal4/LH721 ~/DEV/splitgal4/LH728 --bucket janelia-flylight-imagery-dev --version-tag 1.0 --stage-tag dev --developer-tag svirskasr --project-tag FL --description-tag upload_test --dryrun`