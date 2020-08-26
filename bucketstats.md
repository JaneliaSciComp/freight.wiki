# bucketsize.py
Return the size and number of objects for a specified bucket.
This program respects the AWS_PROFILE variable, or you can use the --profile parameter.

## Setup
You'll need to install the required libraries:

```bash
pip install boto3
```

## Usage
bucketstats.py [OPTIONS]

## Options
--bucket: Optional - S3 bucket

--region: AWS region (defaults to us-east-1)

--metric: metric to report on (defaults to Maximum)

--profile: Optional - if selected, will use specified profile

If a bucket is not specified, all buckets that the current profile can access will be displayed.

## Examples
Gte stats for the janelia-flylight-color-depth-dev bucket:

`python3 bucketstats.py --bucket janelia-flylight-color-depth-dev`