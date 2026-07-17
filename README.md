# Deployment of Java Application using AWS (VPC Three-Tier)

## Introduction :
   This project demonstrates the deployment of a Java-based Student Management Application on AWS using a Three-Tier Architecture. The application is divided into three layers: the Presentation Layer using Nginx, the Application Layer using Apache Tomcat, and the Data Layer using Amazon RDS MySQL. AWS services such as VPC, EC2, Public and Private Subnets, Internet Gateway, NAT Gateway, Route Tables, and Security Groups were used to build a secure and scalable infrastructure. The application allows users to perform student data operations while ensuring secure communication between all three layers.

## Architecture Diagram :
![](./img/diagram.png)

## Deployment Steps :
  Step 1: Create a VPC
   Create a custom VPC with CIDR block 10.0.0.0/16.
   ![](./img/1.png)
   ![](./img/2.png)

  Step 2: Create Public and Private Subnets
    1.Public Subnet (for Nginx)
    2 Private Subnets (for Tomcat and RDS)
    ![](./img/3.png)
    ![](./img/4.png)
    ![](./img/5%20(2).png)
    ![](./img/5.png)
    ![](./img/6.png)
    ![](./img/7.png)

   Step 3: Create and Attach an Internet Gateway
    Create an Internet Gateway.
    Attach it to the VPC.
    Update the Public Route Table. 
    ![](./img/8.png)
    ![](./img/9.png)
    ![](./img/10.png)
    ![](./img/11%20(2).png)
    ![](./img/11.png)
    ![](./img/12.png)
    ![](./img/13.png)
    ![](./img/14.png)
    ![](./img/15.png)


   Step 4: Create a NAT Gateway
    Create an Elastic IP.
    Create a NAT Gateway in the Public Subnet.
    Associate it with the Private Route Table.
    ![](./img/16.png)
    ![](./img/17.png)
    ![](./img/18.png)
    ![](./img/19.png)
    ![](./img/20.png)
    ![](./img/21.png)

   Step 5: Configure Route Tables
     Public Route Table → Internet Gateway
     Private Route Table → NAT Gateway

   Step 6: Create Security Groups
    Configure Security Groups:
    Nginx → Port 80, 22
    Tomcat → Port 8080, 22
    RDS → Port 3306  
    ![](./img/22.png)
    ![](./img/23.png)

   Step 7: Configure Database Connection
    Create the database.
    Import the SQL file.
   Step 8: Create Amazon RDS
    Create a MySQL RDS instance.
    Configure username and password.
    Enable connectivity from the Tomcat server.
    ![](./img/24.png)
    ![](./img/25.png)
    ![](./img/26.png)
    ![](./img/27.png)

   Step 7: Launch EC2 Instances
     Launch EC2 instances for:
     Nginx Server
     Tomcat Server
     ![](./img/28.png)
     ![](./img/29.png)
     ![](./img/30.png)
     ![](./img/31.png)
     ![](./img/32.png)
     ![](./img/33.png)
     ![](./img/34.png)
     ![](./img/35.png)
     ![](./img/36.png)
     ![](./img/37.png)
     ![](./img/38.png)
     ![](./img/39.png)
     ![](./img/40.png)

   Step 8:SSh on bash to access all servers one by one 
     ![](./img/41.png)      
     ![](./img/42.png) 
     ![](./img/43.png) 
     ![](./img/44.png) 
     ![](./img/45.png) 
     ![](./img/46.png) 
     ![](./img/47.png)
     ![](./img/48.png)
     ![](./img/49.png)

   Step 9: Install Nginx
     Install and start Nginx on the public EC2 instance.
      ![](./img/50.png)
      ![](./img/51.png)
      ![](./img/52.png)
      ![](./img/53.png)
      ![](./img/54.png) 

   Step 12: Access the Application
     Open the Nginx Public IP in your browser.
      ![](./img/65.png) 
      ![](./img/66.png) 
      That problem i face at time of access because i dont add database in that.
      ![](./img/68.png)
      ![](./img/67.png) 
      ![](./img/69.png)  
      ![](./img/70.png)
    The Java Student Management Application should load successfully.

## Troubleshoot :
        I face database connectivity error then i allow 3306 port number to the database server and it runs .
        
## Summary :
    This project successfully demonstrates the deployment of a Java web application using AWS Three-Tier Architecture. By separating the application into Presentation, Application, and Database layers, the system achieves improved security, scalability, performance, and maintainability. The project provides a strong foundation for deploying enterprise-level cloud applications on AWS.

      

    




