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
s3cp.py [OPTIONS] [SOURCE_PATHS...]

## Options
--bucket: S3 bucket

--workers: number of workers (defaults to 8)

--order: order file containing files to upload

--endswith: Optional suffix to filter local files

--version-tag: version tag

--stage-tag: stage tag

--developer-tag: developer tag

--project-tag: project tag

--description-tag: description tag

--profile: Optional - if selected, will use specified profile

--dryrun: Optional - if selected, will display file names, but not actually upload them to S3

Note that either **--order**, or **SOURCE_PATHS** and **--buckets** are required.
If an order file is specified, it should be a tab-delimited file containing complete source path and destination bucket/key:

`gen1_mcfo/BJD_100A01_AE_01-20170929_62_B1-40x-Brain-CH1_CDM.png	janelia-flylight-color-depth-dev/FlyLight_Gen1_MCFO/VT000353-20170929_62_B1-GAL4-f-40x-brain-CDM_1.png`

## Examples
Test upload files from two local directories to the janelia-flylight-imagery-dev bucket:

`python3 s3cp.py ~/DEV/splitgal4/LH721 ~/DEV/splitgal4/LH728 --bucket janelia-flylight-imagery-dev --version-tag 1.0 --stage-tag dev --developer-tag svirskasr --project-tag FL --description-tag upload_test --dryrun`