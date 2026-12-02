## About

This repository serves as a resource for instructors teaching **Course-based Undergraduate Research Experience** (CURE) courses that revolve around **publicly available datasets.**

This template GitHub repository can be used to **create, manage, and examine** a compendium of past student projects, as well as **interactively view the metadata** associated with each class dataset. Existing projects can be searched using keywords, while each study’s metadata can be viewed and queried in the following ways: 

-  The **number of times each variable has been used by previous projects** is colour-coded within the metadata table and summarized below the table. 
-  One or more variables can be selected to generate a contingency table, allowing users to quickly **assess if there are enough samples for a given analysis. **
-  One numeric variable at a time can be selected to generate a histogram, allowing users to see the **spread of numeric values**.

## Set Up

The repository produces an HTML website, meaning that users do not require coding experience. To create a class repository from the template, the instructor should: 

1.  Click the green “Use this template” button at the top right of the webpage https://github.com/disobliged/CURE-dataset-repository and select “Create a new repository”. This creates a clean version of the repository on the instructor’s account that is no longer linked to the template. 2.  Give the repository a descriptive name and keep the default settings. 
3.  To activate the website, go to Settings -> Pages. Under Branch, select “main”, set the folder to /docs, and click Save.  
4.  A Deployments tab will appear on the main page of the repository beneath the About section (right side of page). After a few minutes, the website will have initialized and will be accessible at [your username].github.io/[your repository name]. 
5.  All subsequent changes to the repo will trigger a new deployment, ensuring that the website automatically stays up to date. 
6. Add and maintain your datasets as described below.

## Adding and Maintaining Datasets

## File Structure
```
docs/
    ├── css
    ├── cure_search
    │   └── node_modules
    ├── metadata
    └── Project_Database.csv
```
### Important Directories
- ```css``` contains the css code used to design the website,
- ```cure_search``` contains the files used for the CURE Search website,
- ```metadata``` contains the raw ```csv``` files for the datasets used in MICB_V 305,
- ```Project_Database.csv``` contains the datasets used in MICB_V 305 in a human-readable file.

## Dataset Requirements
- The file can have any title, but it must match the filepath provided in the project database file.
- The metadata should be a tidy table in csv or tsv format, where each sample is a row and each variable is a column.
- The metadata table should not include any additional lines (ex. a line of text in a row above the table)
- The metadata should match the version provided to students. This will help to ensure that students accurately report which variables they analyzed.
