# Student Performance Dashboard

The Student Performance Dashboard is a web-based application developed using Python and Streamlit.

This application allows users to create an account, log in securely, and explore the Student Performance dataset through an interactive dashboard.

It uses Microsoft SQL Server to store user account information and provides dataset preview and data visualization features.

## Features

### 1. User Registration (Signup)
- New users can create an account by entering a username and password.
- The program checks whether the username already exists in the database.
- If the username already exists, an error message is displayed.
- If the username is available, a new account is created.
- The password is converted into a secure hash using the Bcrypt library before it is stored in SQL Server.
- This helps protect users' original passwords.

### 2. User Login
- Existing users can log in using their username and password.
- The program checks the entered username in the SQL Server database.
- It compares the entered password with the stored password hash using Bcrypt.
- If the login details are correct, the user can access the dashboard.
- If the details are incorrect, an error message is displayed.

### 3. Database Connection
- The project connects Python with Microsoft SQL Server using the PyODBC library.
- The database name is `studentperformance`.
- Usernames and hashed passwords are stored in the `Users` table.
- SQL queries are used to search for users and save new accounts.

### 4. Session Management
- The project uses Streamlit Session State to manage user login information.
- It stores the login status and username.
- When a user logs in successfully, the application remembers the user's login status.
- The dashboard is displayed only when the user is logged in.

### 5. Logout Functionality
- A Logout button is available on the dashboard.
- When the user clicks Logout, the login status changes to False.
- The stored username is cleared.
- The application returns to the Login and Signup page.

### 6. Dataset Loading
- The project uses Pandas to read the `StudentPerformanceFactors.csv` file.
- The CSV file contains information about student performance and different factors related to it.
- The dataset is loaded when the user successfully logs in and opens the dashboard.

### 7. Dataset Preview
- The dashboard displays a preview of the loaded dataset.
- It shows the total number of rows in the dataset.
- It shows the total number of columns.
- It displays the first 15 records using Pandas.
- This helps users understand the structure and information available in the dataset.

### 8. Data Visualization
- The dashboard provides an interactive bar chart.
- The program identifies numerical columns from the dataset.
- Users can select a numerical column from a dropdown menu.
- A bar chart is created for the selected column.
- The chart displays the first 25 values.
- This feature helps users explore and understand numerical data visually.

## Libraries Used

- **Streamlit:** Creates the web application and dashboard.
- **Pandas:** Reads and manages the CSV dataset.
- **PyODBC:** Connects Python to the SQL Server database.
- **Bcrypt:** Creates secure password hashes and checks passwords during login.

## Technologies Used

- Python
- Streamlit
- Pandas
- PyODBC
- Bcrypt
- Microsoft SQL Server
- CSV Dataset

## Setup and Execution

### 1. Create a Virtual Environment

```bash
python -m venv venv
```

This creates a separate environment for the project.

### 2. Activate the Virtual Environment

```bash
venv\Scripts\activate
```

This activates the virtual environment.

### 3. Install Required Libraries

```bash
pip install streamlit pandas pyodbc bcrypt
```

This installs all the Python libraries required to run the project.

### 4. Database Setup

- Create a database named `studentperformance` in SQL Server.
- Create a table named `Users`.
- The table should contain `username` and `password_hash` columns.
- Make sure SQL Server Express is installed and running.

### 5. Run the Application

```bash
python -m streamlit run app.py
```

This command starts the Streamlit application in the web browser.

## How to Use the Application

1. Open the application in your browser.
2. Select Login or Signup.
3. Create an account if you are a new user.
4. Log in using your username and password.
5. Access the Student Performance Dashboard.
6. View the total rows and columns of the dataset.
7. Explore the first 15 records.
8. Select a numerical column to view its bar chart.
9. Click the Logout button to return to the Login page.

## Conclusion

The Student Performance Dashboard provides a simple way to explore student performance data.

It combines user authentication, SQL Server database connectivity, CSV data handling, and interactive data visualization in one application.

This project demonstrates the use of Python libraries and database connectivity to develop a web-based dashboard.