# ASE-Lab5(Hosting a static HTML file on AWS S3 Bucket)

## Objective
Our objective is to host a static HTML page on AWS S3 Bucket which will be accessible by a URL.

## Introduction 
We have a static HTML page index.html. We have uploaded the html page in the S3 Bucket "aselab5" and then we turned the bucket into a static web hosting server.

## Design/Implementation
* At first, I have created a html page "index.html" with few tags.
![](https://github.com/paul-gmz/ASE-Lab5/blob/master/Documentation/1.PNG)
* I have created a S3 bucket on AWS.
![](https://github.com/paul-gmz/ASE-Lab5/blob/master/Documentation/2.PNG)
* I uploaded my index.html page into the bucket.
![](https://github.com/paul-gmz/ASE-Lab5/blob/master/Documentation/3.PNG)
* I updated the bucket policy to make it public
![](https://github.com/paul-gmz/ASE-Lab5/blob/master/Documentation/4.PNG)
* I then turned the bucket into a static web hosting server.
The static website can be accessible here http://aselab5.s3-website.us-east-2.amazonaws.com
![](https://github.com/paul-gmz/ASE-Lab5/blob/master/Documentation/5.PNG)

## Conclusion
Hosting on AWS s3 bucket is really easy and the website can be accessible here http://aselab5.s3-website.us-east-2.amazonaws.com