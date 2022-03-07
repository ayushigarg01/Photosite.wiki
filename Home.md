## **Section 1) Photosite Application!**

**Project URL -** http://34.230.159.221:3000/user/index

This project describes the MVC (model-view-controller) based photo-sharing website using Ruby-on-Rails with SQLite database and deploying into an Amazon EC2 instance along with hosting the images on Amazon S3. This website provides photos of users with full name and date on which the photo was posted. The website also provides the comments on photos with date and name of the user who posted that comment. With the help of database connectivity the data is fetched from the database and posted it on the website. It is an easily navigable website.

**Procedure:**

1. Create Photo-site Application using RubyMineIDE
2. Create and use Docker container
3. Deploy the Photo-site Application to the docker container
4. Deploy the application using the Docker Container to an EC2 (AWS) instance

Firstly,in the RubyMineIDE I have created 3 models they are, User, Photo and Comment. This will generate migration files for each model. The migration file is used to create tables in the database. Also we can load the data using the migration file. Then I have created two controllers they are photo_controller and user_controller. They act as mediator between models and views. The controllers will automatically create the views where we create the html.erb file that will implement the two URLs as shown below.

**Following URLs are created:**

localhost:3000/user/index - This page displays all the users localhost:3000/photo/id - This page navigates and displays the photos of the selected user and along with the comments The below link is displaying the screenshots of the output of the application https://github.com/ayushigarg01/PhotoSite/wiki/Ruby-on-Rails-application

**The YouTube URL for Photosite RubyMine Application is** https://youtu.be/ppE03qGO6kk

Link for creating Docker locally: https://github.com/ayushigarg01/PhotoSite/wiki/Creating-docker-locally

**The YouTube URL for Docker container deployment is** https://youtu.be/kmHRO-mHrbw

LINK that shows the creation of the EC2 configured instance: https://github.com/ayushigarg01/PhotoSite/wiki/EC2-Instance-Creation

The EC2 instance creation and hosting the IPv4 address of the instance on the browser. Hosting photos on S3 bucket link: https://github.com/ayushigarg01/PhotoSite/wiki/Hosting-Photos-on-S3

****The YouTube URL for EC2 instance creation , s3 bucket creation and runing putty on server**: https://youtu.be/J8a1I1mnQXc
