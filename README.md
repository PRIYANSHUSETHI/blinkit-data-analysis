# Blinkit Data Analysis Project

This repository contains an **Exploratory Data Analysis (EDA)** project
on the **Blinkit dataset**, focused on understanding sales performance,
customer preferences, and outlet characteristics. The analysis leverages
**Python, Pandas, Matplotlib, and Seaborn** to uncover insights and
visualize trends.

------------------------------------------------------------------------

## 📌 Project Overview

The project aims to:\
- Clean and preprocess the Blinkit dataset.\
- Perform descriptive statistical analysis.\
- Explore key factors influencing **sales and ratings**.\
- Visualize sales trends across different product and outlet categories.

------------------------------------------------------------------------

## 🛠️ Tech Stack & Libraries

-   **Python** (Data Analysis & Visualization)\
-   **Pandas** (Data manipulation)\
-   **NumPy** (Numerical computations)\
-   **Matplotlib** (Visualization)\
-   **Seaborn** (Statistical visualization)

------------------------------------------------------------------------

## 📂 Dataset

The dataset used is **`blinkit_data.csv`**, which includes the following
important columns:

-   **Item Fat Content**: Low Fat / Regular (corrected for consistency)\
-   **Item Type**: Type/category of item sold\
-   **Sales**: Total sales per item\
-   **Rating**: Average customer rating\
-   **Outlet Location Type**: Tier/location of outlet\
-   **Outlet Establishment Year**: Year the outlet was set up\
-   **Outlet Size**: Size of outlet (Small / Medium / High)

------------------------------------------------------------------------

## 🔑 Key Features of Analysis

### 1. **Data Cleaning**

-   Standardized inconsistent entries in **`Item Fat Content`**
    (`LF → Low Fat`, `reg → Regular`, etc.).\
-   Performed dataset inspection (`head`, `tail`, `info`, `describe`).

### 2. **Descriptive Statistics**

-   **Total Sales**\
-   **Average Sales**\
-   **Number of Items Sold**\
-   **Average Rating**

### 3. **Exploratory Data Analysis & Visualizations**

✔ **Sales by Item Fat Content** (Pie Chart)\
✔ **Sales by Item Type** (Bar Chart with labels)\
✔ **Fat Content by Outlet** (Grouped Bar Chart)\
✔ **Sales by Establishment Year** (Line Plot with data points)\
✔ **Sales by Outlet Size** (Pie Chart)\
✔ **Sales by Outlet Location** (Bar Plot with Seaborn)

------------------------------------------------------------------------

## 📊 Sample Visualizations

-   **Sales by Item Type**\
    ![Bar Chart
    Example](https://via.placeholder.com/500x250.png?text=Bar+Chart+Example)

-   **Sales by Outlet Size**\
    ![Pie Chart
    Example](https://via.placeholder.com/500x250.png?text=Pie+Chart+Example)

*(Replace placeholders with actual plots if adding to GitHub)*

------------------------------------------------------------------------

## 🚀 How to Run

1.  Clone this repository:

    ``` bash
    git clone https://github.com/yourusername/blinkit-data-analysis.git
    cd blinkit-data-analysis
    ```

2.  Install required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn
    ```

3.  Run the script:

    ``` bash
    python blinkit_data_analysis_project.py
    ```

------------------------------------------------------------------------

## 📈 Insights & Findings

-   **Regular vs Low Fat**: Regular items contribute a slightly higher
    share of sales compared to low-fat items.\
-   **Item Type**: Certain product categories significantly dominate
    sales volume.\
-   **Outlet Establishment Year**: Sales vary based on how long the
    outlet has been in operation.\
-   **Outlet Size & Location**: Larger outlets and certain locations
    generate higher sales.

------------------------------------------------------------------------

## 🔮 Future Enhancements

-   Automate **dashboard generation** with **Plotly or Streamlit**.\
-   Add **predictive modeling** for sales forecasting.\
-   Perform **customer segmentation analysis**.\
-   Improve **data preprocessing & handling of missing values**.

------------------------------------------------------------------------

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!\
Feel free to fork this repo and submit a pull request.

------------------------------------------------------------------------

## 📜 License

This project is licensed under the **MIT License** -- free to use and
modify.
