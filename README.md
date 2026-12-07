# Actual-Vs-Target to Superstore Sales  

This data analysis project aims to provide insight into sales performance target. we focused on a problem with not achieving the sales target.we found that some employees were not achieving their individual targets. we do a Staff Analysis to identify the top-selling product for each employee and the month in which they performed best for that product. This helped us determine which products each employee contributed to the most in terms of sales, allowing us to focus their efforts on those products to help achieve sales targets and increase overall sales.

## Problem Statement

#### Data Extracting

Load data into Power BI  From CSV file.

<img width="1370" height="1004" alt="Get Data From Excel1st" src="https://github.com/user-attachments/assets/80c2fa82-781d-4d8d-9ded-428dcc84a013" />

<img width="1344" height="1027" alt="Get Data From Excel2nd" src="https://github.com/user-attachments/assets/696bc925-17de-4ff4-9d58-07d7158f86f0" />

#### Data Preparation and Cleaning

Step 1: Open power query editor & in view tab under Data preview section, check "column distribution", "column quality" & "column profile" options.
Step 2: Also Check Data quality by use Captlize Each Word & Trim, detect Data type".

   <img width="1920" height="1080" alt="Detect Data Type" src="https://github.com/user-attachments/assets/df8d83c5-dd17-4daa-89d1-f49094297751" />

Step 3: Convert table of target table from pivot form to tabular form 
 
  <img width="1376" height="768" alt="7ba883b0-0d58-4e89-9c7f-36c23aa607f9" src="https://github.com/user-attachments/assets/e125eb1b-4273-4d60-b18d-1b2e3350ad59" />

  Step 4: Merge Quiers to denormalize data 

  <img width="1100" height="955" alt="Denormalize Data" src="https://github.com/user-attachments/assets/62b8c6bc-483c-45f1-9213-7ae2e0a7e9f0" />

  <img width="1164" height="970" alt="Denormalize Data 2nd" src="https://github.com/user-attachments/assets/a5a74980-5748-4f1d-b7c5-c78ee384765c" />

  Step 5: Crate date table to establish time intelligence function

  <img width="1535" height="712" alt="Make date table to use time intellgence function" src="https://github.com/user-attachments/assets/2e554830-35f3-465c-bc9f-d241558f483c" />    

  #### Load Data and create data model

  create model suitable for calculation 
  

  <img width="922" height="619" alt="load data to make data model" src="https://github.com/user-attachments/assets/fbbc2cf2-80f6-48d8-a87c-3e88d058309a" />


  
<img width="1381" height="656" alt="Create DM w two fact table" src="https://github.com/user-attachments/assets/2984db40-e6e2-4cf3-b685-de630d7a4741" />

#### Data Analysis

###### Revenue Measures
kpi
 Revenue compared to pervious year
 target compared to pervious year
 Orders compared to pervious year
 AOV compared to pervious year

Revenue by overtime and contain which quarter not achieve quarter 
Revenue by Supervisor
Revenue by Channel
Revenue by Product group


<img width="1372" height="318" alt="DAX 1" src="https://github.com/user-attachments/assets/15def3ab-10e4-4ba1-b7c5-9fa7f5fe6dae" />


<img width="1147" height="110" alt="AOV" src="https://github.com/user-attachments/assets/9861358f-1d02-41b1-853e-28a9e5151012" />


<img width="1182" height="171" alt="dx3" src="https://github.com/user-attachments/assets/f3a2a5c7-26cf-4c75-bb38-9cc3e2d40c10" />



-use variable- 

<img width="1228" height="641" alt="use var" src="https://github.com/user-attachments/assets/064fd76f-2f12-4b33-85b8-11605b1f2b99" />

-time intelligence function-


<img width="1405" height="662" alt="Use time function" src="https://github.com/user-attachments/assets/ade15c9e-70c2-4ae1-8415-4ac5d55d49d8" />


<img width="1378" height="383" alt="MoM%" src="https://github.com/user-attachments/assets/8aee7ed0-bcd6-4753-aa49-f7007753db9b" />

-Create dynamic title-

<img width="1397" height="290" alt="Create Dunamic title" src="https://github.com/user-attachments/assets/724905f7-eada-4711-842f-3f438da35dfb" />


###### Salesperson Measures

TOP 3 Salesperson
Sales Person Details
Revenue of Product From Salesperson
Revenue By Month 

#### Data Visualize

###### Revenue Dashboard


<img width="1260" height="706" alt="Main Dashboard" src="https://github.com/user-attachments/assets/6c41262b-3249-45a7-a776-2c6918647401" />

use bookmarks to show filters icon

<img width="1920" height="1080" alt="dashboard w filter " src="https://github.com/user-attachments/assets/faf56519-02f9-4319-8986-9bc9b6be2346" />


###### Salesperson Dashboard

use bookmarks to change between Revenue of Product From Salesperson and Revenue By Month


<img width="1376" height="759" alt="Staff Analysis" src="https://github.com/user-attachments/assets/8204ed69-ac44-459f-b5eb-b64ebf62ca50" />


###### Root cause Analysis

<img width="1396" height="762" alt="Root Cause For Time" src="https://github.com/user-attachments/assets/23e39567-3ade-4f63-ad38-49a88db75bdd" />


###### Add tooltip



<img width="993" height="524" alt="Screenshot 2026-12-07 211652" src="https://github.com/user-attachments/assets/bd1be3d0-8243-4a89-a99e-f872aff115d1" />


<img width="748" height="481" alt="Screenshot 2026-12-07 211714" src="https://github.com/user-attachments/assets/771716de-e3fc-4fef-922b-fce2b9b26714" />















