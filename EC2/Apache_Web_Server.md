Apache Web Server Installation and Deployment

1. Introduction

Apache HTTP Server is an open-source web server used to host websites and serve web pages over HTTP.

It allows users to access websites through a web browser.

2. Installation Requirements

* Amazon EC2 instance
* Amazon Linux operating system
* SSH access
* Security Group with HTTP port 80 enabled

3. Apache Installation Commands

Update the system:

sudo dnf update -y

Install Apache:

sudo dnf install httpd -y

Start Apache:

sudo systemctl start httpd

Enable Apache at system startup:

sudo systemctl enable httpd

Check Apache status:

sudo systemctl status httpd

4. Create an HTML Website

Open the Apache web directory:

cd /var/www/html

Create an HTML file:

sudo nano index.html

Add the following HTML:

<!DOCTYPE html>
<html>
<head>
    <title>My AWS Website</title>
</head>
<body>
    <h1>Welcome to My AWS Website</h1>
    <p>Successfully configured an Apache web server.</p>
    <p>Cloud Computing Internship - Module 02</p>
</body>
</html>

Save the file.

5. Test Website Deployment

Open a browser and enter:

http://EC2-PUBLIC-IP

Replace EC2-PUBLIC-IP with the actual public IPv4 address of the EC2 instance.

If the website loads, Apache is serving the HTML page successfully.

6. Troubleshooting

* Check whether Apache is running.
* Verify that port 80 is allowed in the Security Group.
* Check the HTML file location.
* Verify the EC2 public IP address.
* Check the server logs if necessary.

7. Conclusion

Apache HTTP Server provides a simple method to host websites on an EC2 instance. It can serve static HTML pages and support web application hosting.

8. Practical Status

The above commands describe the deployment procedure for an Amazon Linux EC2 instance. Actual EC2 deployment requires an active AWS environment.
