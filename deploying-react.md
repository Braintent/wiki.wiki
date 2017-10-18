Deploying a React app on AWS
============================
http://braintent-seagull-client.s3-website-us-west-1.amazonaws.com
1.  Создать bucket на S3

1.  В Permissions создать политику

    ```json
	    {
  	    "Version":"2012-10-17",
  	    "Statement":[{
  	      "Sid":"PublicReadForGetBucketObjects",
  	      "Effect":"Allow",
  	      "Principal": "*",
    	    "Action":["s3:GetObject"],
    	    "Resource":["arn:aws:s3:::<ИМЯ ПРИЛОЖЕНИЯ>/*"]
  	    }]
	    }
    ```

1.  В **Properties** выбираем **Static website hosting**.
    Указываем **Use this bucket to host a website**.
    В обоих полях **Index document** и **Error document** указываем `index.html`.
