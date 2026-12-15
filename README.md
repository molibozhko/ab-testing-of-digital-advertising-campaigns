# README

# **A/B Testing of Digital Advertising Campaigns**

**Project Overview**

The objective of this project is to compare two digital advertising campaigns (Control and Test) to evaluate their performance in attracting potential customers, generating engagement, and driving conversions.

**Dataset**

The dataset contains daily aggregated data from two digital advertising campaigns: Control and Test (Treatment). It includes information on advertising spend, impressions, reach, website clicks, and subsequent user actions, such as searches, content views, add-to-cart events, and purchases.

The dataset contains following columns:

- **Campaign Name:** Name of the advertising campaign (Control or Test).
- **Date:** Date of the recorded data.
- **Spend [USD]:** Amount spent on the campaign in US dollars.
- **# of Impressions:** Total number of times the ads were displayed.
- **Reach:** Number of unique users who saw the ads.
- **# of Website Clicks:** Total number of clicks on the ads.
- **# of Searches:** Number of searches performed on the website.
- **# of View Content:** Number of content or product views.
- **# of Add to Cart:** Number of products added to the cart.
- **# of Purchase:** Number of completed purchases.

The Control and Test campaign data are provided in two separate datasets:

- control_group.csv
- test_group.csv

Each dataset contains 30 rows and 10 columns.

**Data Source:** [https://www.kaggle.com/datasets/amirmotefaker/ab-testing-dataset/data?select=test_group.csv](https://www.kaggle.com/datasets/amirmotefaker/ab-testing-dataset/data?select=test_group.csv)

**Tools & Technologies**

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

**Project Steps**

**1). Introduction**

- Defining project goals.

**2). Data Loading**

- Imported the dataset into Pandas.

**3). Data Overview**

- The two datasets concatenated before starting the analysis.
- Examined the dataset structure and data types.

**4). Data Quality Assessment and Cleaning**

- Checked for missing values and duplicates.
- Identified incorrect data types and inconsistent values.
- Data types validation.
- Examined invalid numerical values.
- Performed data cleaning where necessary.

**5). A/B Testing**

A Z-test was used to compare the Control and Test groups and determine whether the observed difference between them was statistically significant. 

This test is appropriate for comparing two independent groups with large sample sizes.

**Dashboard**

The dashboard represent the A/B test findings.

**Conclusion**

The changes improved the campaign’s ability to attract clicks but negatively affected subsequent conversion stages.

Assumption: campaign attracted a broader but less relevant audience with lower purchase intent.

Further investigation of audience targeting and user characteristics is recommended to identify the reasons for the decline in conversion efficiency.

**Project Files**

- `python-ab-testing-analysis\notebooks`
    - `A-B Testing of Digital Advertising Campaigns.ipynb` - complete statistical analysis of the A/B test.
- `python-ab-testing-analysis\dashboard`
    - `A-B Testing of Digital Advertising Campaigns.pbix` - dashboard with A/B test findings.
    - `A-B Testing of Digital Advertising Campaigns.png` - screenshot of the dashboard.
- `python-ab-testing-analysis\data`
    - `README.md` - dataset source, link, and description.
- `README.md` - project overview, objectives, findings, and structure.
- `requirements.txt` - list of Python libraries which have been used.