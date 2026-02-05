📸 **AWS Rekognition:** Automated Image Labeling.

📋 **Project Overview**
   This project demonstrates an automated pipeline for image analysis using Amazon Rekognition. It connects to an S3 bucket, retrieves image data, and uses Deep Learning to identify objects, scenes, and concepts with high confidence scores.
  
  **Key Features**
    
    1. Cloud Integration: Seamlessly interacts with AWS S3 using the boto3 SDK.
    
    2. Computer Vision: Detects labels (objects) in images using pre-trained AWS Rekognition models.
    
    3. Data Visualization: Displays processed images and identifies labels using matplotlib and Pillow.
    
    4. Error Handling: Robust validation for S3 object metadata and image formats.

🛠️ **Technical Stack**
  1. Language: Python 3.x

  2. AWS Services: S3 (Storage), Rekognition (AI/ML)
     
  3. Libraries: boto3, matplotlib, Pillow, io.

🚀 **Getting Started**
1. Prerequisites:
   An active AWS Account.
   IAM User with AmazonS3ReadOnlyAccess and AmazonRekognitionFullAccess.
   Python installed on your local machine.

2. Installation
   Clone this repository and install the necessary dependencies:
   
   <img width="1035" height="204" alt="image" src="https://github.com/user-attachments/assets/b73089b2-3182-4276-98aa-c2a76d9ebd08" />

4. Configuration
   Ensure your AWS credentials are set up locally:
   <img width="948" height="152" alt="image" src="https://github.com/user-attachments/assets/17d89f70-ae70-400b-952d-e6bcd8ab7af3" />
   
   Note: Default region used in this project is us-east-1.
   
📊 **Sample Output**
    Once the script runs, it outputs the detected labels and their confidence levels:
    <img width="799" height="665" alt="image" src="https://github.com/user-attachments/assets/3907c696-8bb3-4089-82f5-9ced6277d592" />

