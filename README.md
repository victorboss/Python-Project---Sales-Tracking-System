
# Sales Monitoring System

## Overview
The **Sales Monitoring System** is designed to track and manage sales data across different regions and years. Built with **FastAPI** for the backend and **Streamlit** for the frontend, the system allows users to add, update, and analyze sales data easily. With a clean interface and powerful analytics capabilities, this system helps users monitor performance, track regional sales, and gain insights into product sales across various categories.

### Key Features:
- **Sales Data Management**: Add and update sales data year-wise and region-wise.
- **Regional Data Insights**: View and manage sales data specific to different regions.
- **Sales Summary**: Analyze total sales by product type across a selected date range.
- **Data Visualization**: Interactive graphs and charts to visualize sales data for in-depth analysis.

## Technologies Used
- **Frontend**: **Streamlit** – Lightweight framework to build the interactive web interface.
- **Backend**: **FastAPI** – High-performance API for handling requests and managing sales data.
- **Database**: **MySQL** – A relational database to store sales data for easy access and management.
- **Data Visualization**: **Matplotlib** – Provides various charts like pie and bar charts to visualize sales data.

## Installation

### Prerequisites:
- Python 3.7+
- MySQL running locally or on a server.
- `requirements.txt` (see below for dependencies).

### Steps:
1. Clone the repository:
   ```bash
   git clone https://github.com/your-repo/sales-monitoring.git
   cd sales-monitoring
   ```

2. Install the required Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up the MySQL database:
   - Make sure MySQL is installed and running.
   - Create a database called `victor_db` and set up the `sales` table.
   
4. Configure the database connection in `db_connection.py`:
   ```python
   connection = mysql.connector.connect(
       host="localhost",
       user="root",
       password="root",  # Change the password if needed
       database="victor_db"
   )
   ```

5. Run the FastAPI server:
   ```bash
   uvicorn server:app --reload
   ```

6. Run the Streamlit UI:
   ```bash
   streamlit run app.py
   ```

## File Breakdown:
- **`db_connection.py`**: Contains functions to handle MySQL database operations for sales data.
- **`server.py`**: FastAPI backend that manages endpoints for sales data and analytics.
- **`analysis_ui.py`**: Streamlit UI for monitoring and updating sales data year-wise.
- **`analytics_ui.py`**: Streamlit UI for visualizing sales data through charts and summaries, including pie and bar charts.
- **`app.py`**: Main entry point that integrates the **monitoring** and **analytics** tabs for Streamlit.
- **`requirements.txt`**: Contains the dependencies for the project.

## API Endpoints:
- **`GET /sales_db/year/{sales_year}`**: Fetch sales data for a specific year.
- **`POST /sales_db/year/{sales_year}`**: Add or update sales data for a given year.
- **`GET /sales_db/region/{sales_region}`**: Fetch sales data for a specific region.
- **`POST /sales_db/region/{sales_region}`**: Add or update sales data for a given region.
- **`POST /analytics/`**: Fetch sales summary and analytics for a specific range of years.

## Usage:
- **Monitoring and Updating Sales**: Use the **Monitoring/Updating** tab in the Streamlit UI to input new sales data or update existing records.
- **Sales Analytics**: Use the **Analytics Page** tab in Streamlit to generate and view insights from the sales data using pie charts and bar charts.

## Running Tests:
You can run the system's unit tests to ensure proper functionality.

## Example Data:
Sample response for `GET /sales_db/year/2023`:
```json
[
  {
    "Month": "January",
    "Type": "Ice Cream",
    "Salesperson": "Victor",
    "Sales": 500.0
  }
]
```

Sample response for `POST /analytics/`:
```json
[
  {
    "Type": "Ice Cream",
    "Total": 1500.0
  },
  {
    "Type": "Chocolate",
    "Total": 1200.0
  }
]
```

## Contribution:
Feel free to fork this project and create pull requests for any enhancements or bug fixes. Contributions are welcome!

## License:
This project is open-source and available under the MIT License.
