# List of Reports

**1.** [Disease Status fasting](https://github.com/avniproject/JSSCP/wiki/Diabetes-Reports#1-disease-status-fasting)

**2.** [Disease Status HbA1C](https://github.com/avniproject/JSSCP/wiki/Diabetes-Reports#2-disease-status-hba1c)

**3.** [Patient enrolled with any existing complications](https://github.com/avniproject/JSSCP/wiki/Diabetes-Reports#3-patient-enrolled-with-any-existing-complications)

**4.** [Patient with any new complications](https://github.com/avniproject/JSSCP/wiki/Diabetes-Reports#4-patient-with-any-new-complications)

## 1. Disease Status fasting

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Disease status fasting](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJSSCP%2FReports%2FAggregate%2FDiabetes&reportUnit=%2FJSSCP%2FReports%2FAggregate%2FDiabetes%2FDisease_status_fasting&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

| Characteristics|Number|Proportion|
|:---------------|------|----------|
|Good control||
|Partial controlled||
|Uncontrolled||
|Not Calculated||

**Filters:** 

Observation start date - On encounter date

Observation end date - On encounter date

Cluster - Name of cluster

Age group - Age group (0-30, 31-50, >50)

MCH User - Name of field users

Gender - Male, Female, Other

Caste category - General, ST, SC, OBC

Exited - (Yes/No)

## 2. Disease Status HbA1C

**Criteria / Logic for data:**

**Title of Report in Jasper:** Disease Status HbA1C[Disease Status HbA1C](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJSSCP%2FReports%2FAggregate%2FDiabetes&reportUnit=%2FJSSCP%2FReports%2FAggregate%2FDiabetes%2FDisease_status_HbA1C&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

| Characteristics|Number|Proportion|
|:---------------|------|----------|
|Good control||
|Partial controlled||
|Uncontrolled||
|Not Calculated||

**Filters:** 

Observation start date - On encounter date

Observation end date - On encounter date

Cluster - Name of cluster

Age group - Age group (0-30, 31-50, >50)

MCH User - Name of field users

Gender - Male, Female, Other

Caste category - General, ST, SC, OBC

Exited - (Yes/No)

## 3. Patient enrolled with any existing complications

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Patients enrolled with any existing complications](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJSSCP%2FReports%2FAggregate%2FDiabetes&reportUnit=%2FJSSCP%2FReports%2FAggregate%2FDiabetes%2FPatients_enrolled_with_any_existing_complications&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

| Characteristics|Number|Proportion|
|:---------------|------|----------|
|CVA (Stroke)||
|HTN||
|Neuropathy||
|Retinopathy||
|MI||
|Cardiomyopathy||
|TB||
|Diabetic foot||
|Gastropathy||
|Nepropathy||
|Infection||
|Other||
|None||

**Filters:** 

Start date - On enrolment date

End date - On enrolment date

Cluster - Name of cluster

Age group - Age group (0-30, 31-50, >50)

MCH User - Name of field users

Gender - Male, Female, Other

Caste category - General, ST, SC, OBC

Exited - (Yes/No)

## 4. Patient with any new complications

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Patients with any new complications](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJSSCP%2FReports%2FAggregate%2FDiabetes&reportUnit=%2FJSSCP%2FReports%2FAggregate%2FDiabetes%2FPatients_with_any_new_complications&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

| Characteristics|Number|Proportion|
|:---------------|------|----------|
|CVA (Stroke)||
|HTN||
|Neuropathy||
|Retinopathy||
|MI||
|Cardiomyopathy||
|TB||
|Diabetic foot||
|Gastropathy||
|Nepropathy||
|Infection||
|None||
|Other||
|Followup not done||

**Filters:** 

Observation start date - On encounter date

Observation end date - On encounter date

Cluster - Name of cluster

Age group - Age group (0-30, 31-50, >50)

MCH User - Name of field users

Gender - Male, Female, Other

Caste category - General, ST, SC, OBC

Exited - (Yes/No)