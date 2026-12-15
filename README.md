* Project 1:
How are manner of death (suicide vs. accident), race/ethnicity, sex, and homelessness status associated with age at death in Santa Clara County?

* Author:             HIEN VO  

* Submission Date:    Dec 14, 2026

* Project Description:   
  This project uses multiple linear regression models to address the associations between manner of death (suicide vs. accident), race/ethnicity, sex, and homelessness status and age at death. Interaction terms were added to examines whether the difference in age at death between suicide and accidental deaths varies by homelessness status and whether this difference has changed over the study period. 
  This study analyzes 8,522 observations of suicide and accidental deaths selected from 37,510 death cases recorded by the Santa Clara County Medical Examiner-Coroner from 2018 to 2026.


* Project structure:  
    - `P2.qmd` : R code and written analysis for the project
    
    - `P2.pdf' : The PDF file that generated from `P2.qmd`
    
    - `DataP2/` : Folder containing the raw data sets 
        `Medical_Examiner-Coroner,_Full_dataset_20261212.csv`: contains 37,510 full death cases.
        `Medical_Examiner-Coroner,_Suicide_Deaths_dataset_20261212.csv`: contains 1,378 suicide death cases.
        `Medical_Examiner-Coroner,_Unhoused_(Homeless)_Deaths_dataset_20261212.csv`: contains 1,769 deaths among individuals experiencing homelessnes. 

    - `README.md`: Project information  
    
 
* Data Sources:  

  The three datasets are obtained from the California Open Data sources.  
  All three datasets are published by the Santa Clara County Medical Examiner-Coroner
  
  Medical Examiner-Coroner, Full dataset [Data set]. Santa Clara County Open Data. 
  https://data.sccgov.org/Health/Medical-Examiner-Coroner-Full-dataset/s3fb-yrjp/about_data
  
  Medical Examiner-Coroner, Suicide Deaths dataset [Data set]. 
  https://data.sccgov.org/Health/Medical-Examiner-Coroner-Suicide-Deaths-dataset/aw9t-m5w4/about_data
  
  Medical Examiner-Coroner, Unhoused (Homeless) Deaths dataset [Data set]. 
  https://data.sccgov.org/Health/Medical-Examiner-Coroner-Unhoused-Homeless-Deaths-/kemd-3zbq/about_data
  
  
  R Core Team (2026). R: A Language and Environment for Statistical Computing. R Foundation for Statistical Computing, Vienna, Austria.
    

* External Resources and LLM Use:  

Chat GPT and Grammarly were used as an external resources for some specific tasks in this project, including:
- Helping troubleshoot Quarto errors.
- Creating Figure 1 and Figure 4.
- Assisting with formatting figures and tables.
- Reviewing grammar and sentence structure.



