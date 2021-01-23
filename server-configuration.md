Setting up the Wordpress server on AWS EC2 Amazon Linux 2 computer.

### Technical Requirements

These enable php (the programming language Wordpress is written in) extensions required for some plugins.

`sudo yum install php-xml`
`composer require squizlabs/php_codesniffer`

### Assets

You want to store uploaded assets (images) in the cloud, not on the server or in the repo. This makes it cheaper and faster to show them to people who download them from the cloud.
The AWS file system is called S3 and the cloud for sharing assets is called Cloudfront.

`composer require wpackagist-plugin/amazon-web-services`
`composer require wpackagist-plugin/amazon-s3-and-cloudfront`

### Emails

If you forget your password you'll need to reset with an email. Site subscribers also will want emails about your updates. SES is Simple Email Service, and the wp-ses plugin will let you send the emails with AWS.

`composer require wpackagist-plugin/wp-ses`

### Security

SECURITY!

`composer require wpackagist-plugin/wp-cerber`