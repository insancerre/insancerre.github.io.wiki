# Wordpress Server

## What This Is

Steps followed when setting up the Wordpress server on AWS EC2 Amazon Linux 2 computer.

## Installing Composer and Plugins

### Downloading Composer

We will work in the ec2-user's home directory `/home/ec2-user/` (`~` is an alias for `$HOME`).

`cd ~`

`sudo curl -sS https://getcomposer.org/installer | sudo php`

`sudo mv composer.phar /usr/local/bin/composer`

`sudo ln -s /usr/local/bin/composer /usr/bin/composer`

`composer --version`

Composer 2.0 is the default as of October, 2019. It is too new for many good plugins and needs to be rolled back for compatibility.

`sudo composer self-update 1.10.6`

`composer --version`

### Install Wordpress Bedrock

Bedrock is the developer-friendly version of Wordpress.

`composer create-project roots/bedrock`

`cd bedrock`

Installing multisite compatibility from the beginning in case you want that.

`composer require roots/multisite-url-fixer`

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

[SECURITY!](https://www.youtube.com/watch?v=aKV3jXOiPOU)

`composer require wpackagist-plugin/wp-cerber`