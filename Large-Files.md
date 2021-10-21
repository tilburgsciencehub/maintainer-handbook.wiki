# Dealing with Large Files

We do not host very large files directly on GitHub. Instead, we host them on a AWS S3 bucket.

If the bucket is publicly accessible, you can then link to any object in the bucket from your website. For instance, with a CTA button:

```
{{% cta-primary-center "Download now" "urltoyourbucketobject" %}}
```

![](latex.png)

## Embed PDFs hosted on S3 directly on the site

If the asset hosted on the S3 bucket is a PDF file, instead of simply linking to it, you may also want to **embed it into the website**.

You can do so by using our custom-made Hugo shortcode: `{{< embed-pdf url="urltoyourbucketobject" >}}`

The `embed-pdf` shortcode is already fully implemented in the **[Hugo for Tilburg](https://github.com/tilburgsciencehub/hugo-for-tilburg)** template, and you can see it in action on our [Data Mining for Business and Governance course](https://datamining.tilburgsciencehub.com/docs/lectures/week-1-1/).

You can find the code for the shortcode [here](https://github.com/tilburgsciencehub/hugo-for-tilburg/blob/master/layouts/shortcodes/embed-pdf.html). As you can see, it is based on [PDF.js](https://mozilla.github.io/pdf.js/).

Supposing the shortcode is enabled on your Hugo website, follow these steps to embed PDFs in your pages.

### Set up the bucket

First, you will need to properly set up your AWS S3 bucket.

1. Choose a bucket or create a new one. The bucket `tilburgsciencehub` is already correctly set up for this purpose.
2. From the **Permissions** tab on your S3 console, enable public access to your bucket. Turn **off** the *Block all public access* features.

![](s3bucket.png)

3. Add the following **bucket policy**:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::yourbucketname/*"
        }
    ]
}
```

Remember to substitute `yourbucketname` with your bucket name. Keep the `/*` after that to enable public access recursively to all directories in your bucket.

4. Lastly, add the following **CORS (cross-origin resource sharing) configuration** to allow cross-origin requests for your bucket:
```json
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "PUT",
            "POST",
            "DELETE"
        ],
        "AllowedOrigins": [
            "http://www.example1.com"
        ],
        "ExposeHeaders": []
    },
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "PUT",
            "POST",
            "DELETE"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": []
    },
    {
        "AllowedHeaders": [],
        "AllowedMethods": [
            "GET"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": []
    }
]
```

This document contains the rules that identify the origins that you will allow to access your bucket, the operations (HTTP methods) that will support for each origin, and other operation-specific information. You can read more about this [here](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html).

### Link from the website

After uploading your files to the bucket, you can finally link to them from your Hugo website using the above-mentioned shortcode!

For instance:
```{{< embed-pdf url="https://dmbg-course.s3.eu-central-1.amazonaws.com/lectures/week-1-2.pdf" >}}```
