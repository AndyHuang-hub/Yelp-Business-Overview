# Yelp Business Overview

*Extract, Load and Transform Yelp Business Dataset into OneLake with Medallion Architecture, and visualize by Power BI*

**Author:** Mosha Huang (Andy) | **Date:** December 2026 | **Reading Time:** 10 min 

**Stack:** Microsoft Fabric · OneLake · PySpark · Power BI  

**Link for a Video Explanation:** https://youtu.be/EH5Qw9dBH2I

![Microsoft Onelake](images/onelake.png)

---

<!-- 
WRITING GOAL:
Write for a technical reader (e.g., hiring manager, analyst, data scientist, or fellow engineer) who understands data/software concepts but does not know your project. Tell the story of ONE coherent data engineering system rather than listing milestone answers as disconnected bullets.
-->

## 1. Problem, Comsumer, and Data

- **Intended Consumer:** Data Engineers who want to do downstream analysis based on the Yelp Business Dataset / Yelp users who is interested in an overview of all covered businesses

- **Problem and Need:** The raw Yelp Business Dataset is a row based, semi-structured JSON with nested maps, missing and inconsistent values. Flattening and up the cleaning up the dataset for data analysts is necessary. At the same time, Yelp Business is a large dataset consisting of 150,000 businesses and millions of reviews. Efficient accessing is required for interactive visualizations. 

- **Value:** Gives an demonstration of the distribution Yelp App related businesses, which would be helpful for Yelp users, as well as the onwers for business decision making. It also helps with the data engineers to use the clean data for downstream analysis.

- **Datasets and Source System:** Yelp business dataset with the Yelp Open Dataset Portal

- **Notable Data Characteristics:** First, there are nested attributes to be flattened. Second, the large scale of this dataset requires it to be able to be efficiently visited. In the end, the dataset updates with a relatively low frequency.

![Yelp Dataset](images/dataset-card.png)


## 2. Pipeline Architecture and Implementation

### Storage
The JSON files are saved in the landing zone (lake). For the bronze layer, silver layer and gold layer, the tables are all delta table saved in the OneLake LakeHouse.

### Ingestion
The data was downloaded from the Yelp website to local, and being uploaded to the LakeHouse later on. The JSON file was read into RAM as a PySpark Dataframe, then saved as a delta table. 

### Transformations, Data Quality, and Data Model

#### Transformations
- **Flattening:** Flatten one conlumn of nested attributes into multiple columns.

- **Dedeplicating:** Drop out the duplicated rows with the same photo id or business id.

- **Type Shifting:** Shift some strings into boolean values or integers.

- **Standarlization:** For string variables indicating the same variable, making them the same string by using the same lower/upper case formats.

#### Data Quality Issues
- **Duplicated Rows:** Some rows share the same photo id or business id. This issue could be addressed by simply removing the duplicated rows.

- **Inconsistent Values:** For the same object, there might be multiple "Spellings". This issue could be addressed by checking the upper/lower cases, and other special prefix like "^t", and substitute the string variable with the standard "spelling".

#### Data Model
Three gold layer delta tables: gold_spatial_distribution, gold_time_distribution, gold_word_cloud, which count the number of open businesses in each city/state, on each day at each hour, and for each industry.

![Medallion-architecture](images/Medallion-architecture.png)

### Serving
- **Dashboard:** A dashboard is built on the gold layer delta tables by Power BI. The time, spatial and industrial distribution of businesses could be visualized.

- **Output Files:** The data from the silver layer could be downloaded as CSV files for downstream analysis.

![DashBoard](images/DashBoard.png)

## 3. Production and Future State Design


### Data Contract
Delta tables have strict schema control  in writing and reading. Consumers can definitely rely on the schema of this data pipeline.

### Orchestration
Delta tables also have good abilities of failure handling. If there is corrupted data in the dataflow, the pipeline would simply skip it, and the overall dataflow would not be influenced.

### Governance and Security
The specific names of bsinesses are included in this dataset. The privacy risks should be handled with extra care.

### Monitoring / DataOps
For each layer, the write-in results would be printed out explicitly. Delta tables help us to make sure that the new data would follow the schema so long as it is successfully written into the delta table.

## 4. Key Engineering Decisions and Tradeoffs


### Decision 1: Choosing the Yelp Business Dataset
- **Alternatives Considered:** Yelp Photo Dataset
- **Why This Approach:** Tabular datas are easier to process
- **Tradeoffs Introduced:** The results are efficiently generated. I can even build a dashboard using Power BI. However, I lost the important information contained in the images.

### Decision 2: Adopting Medallion Architecture for the data pipeline
- **Alternatives Considered:** Using ELT method, clean up the JSON file then load it into the delta table.
- **Why This Approach:** The Yelp Business dataset requires complicated data pre-processing processes. It is also a large dataset at the same time. Using ETL method could increase both roubustness and efficiency.
- **Tradeoffs Introduced:** It would take mextra storage in the bronze layer. However, storage is much cheaper than memory and computation.

### Decision 3: Serving the result with interactive visualization.
- **Alternatives Considered:** Serving the results using matplotlib
- **Why This Approach:** Interactive visualizations supported by Power BI contains more information. It cann attract more potential users as well.
- **Tradeoffs Introduced:** Visualization with Python is more flexible. However, here Power BI is enough to support all the visualization requirements.

---

## 5. Lessons Learned and Next Steps

<!-- Conclude reflectively by tying together technical challenges, resolutions, takeaways, and future improvements. -->

- **Key Technical Challenges:** I need to learn Microsoft Fabric, OneLake and Power BI from scratch. I was not familiar with all the related storage structure, function, and errors.
- **How They Were Addressed:** Learn one tool at a time with the help of large language model would be helpful. At the same time, you can run one example successfully first then seek improvements.
- **What I Learned:** Learning to use different tools would be a key skill for software engineers and data engineers.
- **Future Improvements:** I might explore different tools for data pipeline other than MicroSoft OneLake. I might even build some data processing tools by myself, or help improving the existing tools.

---

## Repository Structure

```text
.
├── README.md        # Final technical blog post / project report
├── images/          # Diagrams and screenshots referenced in this README
└── .gitignore       # Excluded raw data and local environment files
```
