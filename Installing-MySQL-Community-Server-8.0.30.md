# MySQL Installation and Configuration

_**NOTE: This guide will be done on Windows 10/11. There will be a linux/unix configuration guide for mac/linux users.**_

Download MySQL
Windows 10: https://dev.mysql.com/downloads/file/?id=512698
Mac: https://dev.mysql.com/downloads/mysql/

If unsure which file to download, refer to this video. The video will explain how to install and setup MySQL on your MacBook.
For Mac, https://www.youtube.com/watch?v=2cvH0HRjZF8

# Installation of MySQL

****_**NOTE: Please replace my name with your name in any of the screenshots. Also, some of the screens are not listed here that's because it is only a screen where you have to click next or execute. **_****

After downloading, run the installer.

1. 
![01](https://user-images.githubusercontent.com/67284885/184162670-44d2db73-02ca-4cb2-be6c-56cf54b45348.png)

2.
![02](https://user-images.githubusercontent.com/67284885/184163184-acf1afdd-65f5-410c-be2a-ae56b37aa830.png)

3.
![03](https://user-images.githubusercontent.com/67284885/184163217-a6af1649-13f1-40b9-b733-70b48de93f1d.png)

4.
![04](https://user-images.githubusercontent.com/67284885/184163357-2c2881cb-bcb7-4900-a679-0dd86b7ec91f.png)

5.
![05](https://user-images.githubusercontent.com/67284885/184163404-3e9c5464-df1a-47dc-9e5d-4acac3a8d740.png)

6.
![06](https://user-images.githubusercontent.com/67284885/184163464-afdbd557-dfd1-4d3a-952e-4d4a92a4f18c.png)

7.
![07](https://user-images.githubusercontent.com/67284885/184163521-6a54c965-059e-44af-b0b8-fb3fec6b4ddc.png)

8.
![08](https://user-images.githubusercontent.com/67284885/184163574-15ce6a39-2469-469b-9a73-699eac4354e4.png)

9.
![09](https://user-images.githubusercontent.com/67284885/184163648-c88aa2c1-ab7e-43c9-804b-7a9d1aa18369.png)

10.
![10](https://user-images.githubusercontent.com/67284885/184163707-e576040e-7090-4ff2-81f2-a3b4e79ac322.png)

11.
![11](https://user-images.githubusercontent.com/67284885/184163784-fcd4e129-6778-45d6-9520-d9843dfdae55.png)

12. Click Next or Execute (No Image)

13.
![13](https://user-images.githubusercontent.com/67284885/184165197-f675dd05-cc07-4a9a-8dc2-8d1c31ee8bc2.png)

14.
![14](https://user-images.githubusercontent.com/67284885/184165221-c51de856-9464-4072-b5a9-a1b401b2e799.png)

15.
![15](https://user-images.githubusercontent.com/67284885/184165250-3cc362c4-4758-4bd1-b4fc-44c3fe6351bc.png)

16.
![16](https://user-images.githubusercontent.com/67284885/184165271-1375aa5b-d785-4739-a01e-a0000c2e2d9a.png)

17.
![17](https://user-images.githubusercontent.com/67284885/184165637-fa14ea74-d52f-4570-90af-f4ac2f0d9c68.png)

# Configure MySQL environment

There are many MySQL Clients and SQL/database clients that are able to access and manage MYSQL Server. There are GUIs' like [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) (which will be installed if you download and installed the complete package for windows and mac.) To mention a few others, [PhpMyAdmin](https://www.phpmyadmin.net/downloads/), dbForge Studio (paid software) and [DBeaver](https://dbeaver.io/download/).

The is guide will use the terminal or command line interface (cli) to interact with MySQL Server. It's recommend to use a GUI Client if you planning to use MySQL extensively. However, this guide will just how to setup basic users, change passwords etc. Mainly just the configuration of MySQL Server.

## Set MySQL environment variable




 