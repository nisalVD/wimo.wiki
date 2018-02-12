**1\.** Sign up for an account at https://aws.amazon.com/s3/, if you haven't already.

![amazon1](https://preview.ibb.co/jPmdac/s3_deployment_1.png)

**2\.** Sign in at the top right hand side and click on the S3 option under the services tab at the top.

![amazon2](https://preview.ibb.co/moe0MH/s3_deployment_2.png)

**3\.** Click on create bucket, enter a bucket name and enter the correct region. For Australian users, pick the appropriate Asia Pacific region.

![amazon3](https://image.ibb.co/mkdS1H/s3_deployment_3.png)
![amazon4](https://preview.ibb.co/kTJugH/s3_deployment_4.png)
 
There are a slew of other options that you may toggle if they are relevant for your purposes, otherwise for the purposes of a simple deployment, continue following these instructions.

**4\.** You should be on the overview page of your newly created bucket, select the 'Properties' tab.

![amazon5](https://preview.ibb.co/nhThMS/s3_deployment_5.png)
![amazon6](https://preview.ibb.co/iGnFan/s3_deployment_6.png)

**5\.** On the properties page, click on the static website hosting box

![amazon7](https://preview.ibb.co/khSqrS/s3_deployment_7.png)

From here, toggle 'Use this bucket to host a website' on. Enter 'index.html' for the Index document and the Error Document and press save.

**6\.** Click on the permissions tab, and click on 'Bucket policy'

![amazon8](https://preview.ibb.co/eRG3d7/s3_deployment_8.png)

Enter the following code and press Save:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AddPerm",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::**BucketName**/*"
        }
    ]
}
```

This enables external visitors to access and read the site, Amazon will provide warnings but for our purposes this will be fine.

**7\.** Back on the overview page, select 'Upload' and select/drag and drop files onto the field. 

![amazon9](https://preview.ibb.co/jC5X5n/s3_deployment_9.png)
![amazon10](https://preview.ibb.co/eM35rS/s3_deployment_10.png)

Make sure your files are condensed and not too big. Running 'yarn build' is probably the best way to do this.

**8\.** Press 'Upload' and you're done! Go to the permissions tab and select 'Static Website Hosting' to find your link (look for 'Endpoint:' at the top)

![amazon11](https://preview.ibb.co/ibzQQn/s3_deployment_11.png)
