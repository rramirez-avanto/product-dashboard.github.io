# Product Department Dashboard

A comprehensive, interactive web dashboard designed to track key metrics, initiative progress, and team performance for the Avanto Product Department.

![Dashboard Screenshot](screenshot.png) 
*(Note: You can replace `screenshot.png` with an actual screenshot of your dashboard.)*

---

## ✨ Features

This dashboard provides a rich, at-a-glance overview of the department's activities through a variety of visualizations.

### Key Performance Indicators (KPIs)
- **Total Initiatives**: Total count of all ongoing and completed initiatives.
- **% Completion**: The average completion percentage across all initiatives.
- **Avg Days to Concept**: Average time taken from concept to completion for initiatives.
- **Avg % Bugs Attended**: Overall percentage of reported bugs that have been attended to.
- **Planned Releases**: Total count of upcoming planned releases.

### Interactive Filtering
- **Dynamic Dropdowns**: Filter the entire dashboard's data by Business Analyst (BA), Designer, Team, and Delivery Quarter.
- **Instant Updates**: All charts and KPIs react instantly to filter selections.

### Visualizations
- **Initiatives by BA & Designer**: Horizontal bar chart showing workload distribution.
- **% of Completion by BA & Designer**: Radar chart comparing the average completion rate for each team member.
- **Initiatives By Delivery Status**: Doughnut chart showing the breakdown of current initiative statuses.
- **Avg Days to Concept vs Target**: A "heat bar" comparing the average effort against a 15-day target.
- **Avg Days to Concept By BA**: Bar chart comparing performance between key BAs.
- **Delivery Status by BA**: Stacked bar chart showing status breakdown per BA.
- **GWOW Gate 1 Status**: Doughnut chart showing the Complete/Incomplete status for Gate 1.
- **GWOW Gate 1 Status by BA**: Stacked bar chart providing a deeper dive into Gate 1 status per BA.
- **Initiatives by Quarter**: An interactive Gantt chart visualizing the timeline of all initiatives.
- **Bug Attendance Variation (Monthly)**: A combination bar and line chart showing bugs reported vs. attended, and the attendance rate over time.
- **Release Plan Timeline**: A Gantt-style milestone chart visualizing the timeline for upcoming releases.

### Static Side Panel
- **Company Branding**: Features the Avanto logo and branding.
- **Department Contacts**: A dynamically generated list of Product Department members with their photo, role, and email.
- **"Contact Us" Button**: A convenient `mailto:` link to compose an email to the Head of Product with all other members CC'd.

---

## 📊 Data Sources

The dashboard aggregates data from multiple sources:

- **Google Apps Script API**: The primary data source for all initiatives. This is a published web app URL from a Google Sheet that returns data in JSON format.
- **`pd.json`**: Contains the contact information for the Product Department members displayed in the left panel.
- **`bugs.json`**: Provides monthly data on bugs reported, bugs attended, and the attendance rate.
- **`releases.json`**: Contains a list of planned releases and their `DevelopmentDone` dates for the timeline chart.

---

## 🚀 Setup and Installation

This is a static web project and is very simple to run locally.

1.  **Download or Clone**: Get all the project files (`index.html`, `dashboard.css`, and all `.json` files) and place them in a single folder.

2.  **Run a Local Server**: Due to browser security policies (CORS), you cannot open `index.html` directly from the file system if you want to load the local `.json` files. You need to serve the files from a local web server.
    -   **Using VS Code**: The easiest way is to use the Live Server extension. After installing it, right-click on `index.html` and select "Open with Live Server".
    -   **Using Python**: If you have Python installed, navigate to the project folder in your terminal and run:
        ```bash
        # For Python 3
        python -m http.server
        ```
        Then, open your browser and go to `http://localhost:8000`.

3.  **View Dashboard**: The dashboard should now be running in your browser.

---

## 🛠️ Technologies Used

- **HTML5**
- **CSS3** (with Flexbox and Grid for layout)
- **JavaScript (ES6+)**
- **Chart.js**: For creating most of the charts (bar, doughnut, radar, etc.).
- **Frappe Gantt**: For the interactive Gantt and timeline charts.
