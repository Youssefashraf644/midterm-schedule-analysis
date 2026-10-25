#  Midterm Schedule Analysis & Dashboard

##  Project Overview
This project extracts a student's personal midterm exam schedule from a university-wide Excel sheet, cleans the data using Python, and visualizes the schedule in an interactive Power BI dashboard.

##  Tools Used
- **Python (pandas)**: Data extraction, cleaning, and formatting.
- **Power BI**: Data visualization and dashboard creation.
- **GitHub**: Version control.

##  How It Works
1. **Data Extraction (`mid_finder.ipynb`)**: 
   - Automatically detects the correct header row in a messy Excel file.
   - Uses exact-token matching to filter only the exams for a specific Student ID (`231000180`).
   - Cleans and splits the date/time strings into proper `datetime` and `time` formats.
   - Exports the final clean data to `my_exams_clean.csv`.
2. **Dashboard (`midterm-dashboard.pbix`)**:
   - **Table**: Displays the full schedule sorted chronologically.
   - **Timeline**: Visualizes exam durations.
   - **KPIs**: Highlights the total number of exams and the earliest upcoming exam.

## How to Use
- Run the Jupyter Notebook to generate the clean CSV file.
- Open the `.pbix` file in Power BI Desktop to view the dashboard.

![Dashboard Preview](dashboard-preview.png)