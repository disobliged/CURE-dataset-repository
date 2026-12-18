## About

This repository serves as a resource for instructors teaching **Course-based Undergraduate Research Experience** (CURE) courses that revolve around **publicly available datasets.**

This template GitHub repository can be used to **create, manage, and examine** a compendium of past student projects, as well as **interactively view the metadata** associated with each class dataset. Existing projects can be searched using keywords, while each study’s metadata can be viewed and queried in the following ways: 

-  The **number of times each variable has been used by previous projects** is colour-coded within the metadata table and summarized below the table. 
-  One or more variables can be selected to generate a contingency table, allowing users to quickly **assess if there are enough samples for a given analysis.**
-  One numeric variable at a time can be selected to generate a histogram, allowing users to see the **spread of numeric values**.

## Set Up

The repository produces an HTML website, meaning that users do not require coding experience. To create a class repository from the template, the instructor should: 

1.  Click the green “Use this template” button at the top right of the webpage https://github.com/disobliged/CURE-dataset-repository and select “Create a new repository.” This creates a clean version of the repository on the instructor’s account that is no longer linked to the template.
2.  Give the repository a descriptive name and keep the default settings. 
3.  To activate the website, go to Settings -> Pages. Under Branch, select “main”, set the folder to ```/docs```, and click Save.  
4.  A Deployments tab will appear on the main page of the repository beneath the About section (right side of page). After a few minutes, the website will have initialized and will be accessible at ```[your username].github.io/[your repository name]```. 
5.  All subsequent changes to the repo will trigger a new deployment, ensuring that the website automatically stays up to date. 
6. Add and maintain your datasets as described below.

## Adding and Maintaining Datasets

Metadata files for each dataset should be uploaded to ```/docs/metadata/datasets```. Two examples are provided for reference - see the ```/docs/metadata page``` for more details.

The only file that requires continual updating is the ```Project_Database.csv``` file, located in the ```/docs/``` folder. This file records:

-    All of the available datasets for your class
-    All of the projects completed by students each semester
-    Basic information about each project (titles, key outcome variables, etc)

This file is essential for the rest of the website to function. It is recommended to update the file before the start of each new semester by adding all projects from the previous semester. This information can be easily collected from students via a simple survey. The minimum required information for each row is:

-    ```Data_Name``` (name of the dataset)
-    ```Data_Metadata``` (file path to the metadata table within the repo)
-    ```Paper_Metadata_Columns``` (the key outcome variables used per study - the number of times each variable is used is tracked, which helps students find novel projects)

Other columns are technically optional, although the website’s search functions will not work as well without them.

The project database can be downloaded, updated, and re-uploaded manually through github.com; however, it is easier in the long term to use a service such as GitHub Desktop to sync the repository to your personal computer. Any updates made on your own computer must be pushed to the online repository before they will be reflected in the repository website - please see GitHub Desktop documentation for more information.

## Using the Website

Once the website is live, the students and/or the teaching team can use it to rapidly explore available class datasets, including summaries of past projects as well as querying the sample sizes of each variable.
