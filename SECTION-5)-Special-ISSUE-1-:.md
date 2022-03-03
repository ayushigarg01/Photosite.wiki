Solution for Issue 1:
What happens when an instance stops running?" When an instance stops, there is a loss of data where we have to create instances again. To prevent re-setup, We can create the image and can be viewed under AMI. 

Next We can use the AWS Command Line Interface (AWS CLI) to run a VM Import/Export job. Then, a copy of server is created as an Amazon Machine Image (AMI) and uploaded to an Amazon Simple Storage Service (Amazon S3) bucket. 

You can launch the AMI as an EC2 instance. Before importing a VM, we need to prepare your AWS environment by creating a service account with appropriate permissions, and must prepare our locally hosted VM so that it will be accessible once it is imported into AWS. Install the AWS CLI on an on-premises client and configure it with the AWS credentials generated for the VM import user. 

Create a new S3 bucket in the same AWS Region of EC2 instance and create an IAM role with trust-policy.json. Replace disk-image-file-bucket with your S3 bucket name. 

Then Upload the image to the S3 bucket. Now run the AWS CLI command import-image. 

Finally the image will be imported as an AMI, then we should launch the instance from an AMI with choosing instance type and configuring it.

![1](https://user-images.githubusercontent.com/91152845/156527506-f6496bbc-c68c-49fc-b428-5146e29ee731.png)

![2](https://user-images.githubusercontent.com/91152845/156527510-89f92687-8304-435c-aa46-e2e2ad631d74.png)

![3](https://user-images.githubusercontent.com/91152845/156527513-d05c6331-0355-4ae4-9afa-badd2cc0eb3c.png)

![4](https://user-images.githubusercontent.com/91152845/156527514-2f3edc1d-b708-4bb5-92f9-83c382f6b901.png)

![5](https://user-images.githubusercontent.com/91152845/156527515-40dfc7c4-4ef0-4c4f-9ba3-d9d7a0539b7b.png)

![6](https://user-images.githubusercontent.com/91152845/156527516-3f6b9ca8-2488-4f0a-988d-6df586111eb6.png)

![7](https://user-images.githubusercontent.com/91152845/156527518-21514c6e-8c04-4227-96b3-a4389761bba6.png)
