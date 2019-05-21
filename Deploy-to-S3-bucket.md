## Deploy to S3-bucket

* create bucket
  * set name
  * add permissions
  * create bucket
* set up static web hosting
  * select properties
  * select Static web hosting
  * select Use this bucket to host a website
* add permissions
  * select Bucket Policy
  * copy/paste json below

` {
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicReadAccess",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::example-bucket/*"
      ]
    }
  ]
}`

* deploy React app
  * add `aws s3 sync build/ s3://example-bucket` to package.json
  * run build and deploy `npm run-script build && npm run-script deploy`