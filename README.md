Employee Feedback – Star Rating Dashboard (Internal Team)

----------------------------------------------------------
Project Overview:
----------------------------------------------------------
This Power BI dashboard is created to visualize internal team feedback using a simple star rating system. The primary aim is to provide an easy, clean, and insightful overview of how employees are rated based on internal feedback. No sensitive data is included, making this dashboard safe for inter-team visibility.

----------------------------------------------------------
Objectives:
----------------------------------------------------------
- Display employee-wise star ratings.
- Identify top-rated and low-rated team members quickly.
- Provide an interactive and clean report for internal use.
- Keep the dataset minimal and easy to manage.

----------------------------------------------------------
Dataset Structure:
----------------------------------------------------------
Only two columns are used for simplicity:
1. Employee - Contains employee names.
2. Star Rating - A number from 1 to 5 indicating feedback rating.

----------------------------------------------------------
Power BI Visuals Used:
----------------------------------------------------------
1. Matrix Visual – Lists all employees with their respective ratings. Useful for tabular view and exporting.
2. Slicer (Filter) – Allows filtering the report by employee name.
3. Card Visual – Shows the overall average star rating.
4. Bar/Column Chart – Visualizes the distribution of ratings (e.g., how many 5-star, 4-star, etc.).

----------------------------------------------------------
Key Measure Example:
----------------------------------------------------------
Average Rating = AVERAGE('Table'[Rating])

----------------------------------------------------------
How to Use:
----------------------------------------------------------
1. Open the report in Power BI Desktop.
2. Use the slicer to select specific employees if needed.
3. Review the star visuals and matrix to understand ratings.
4. Check the average rating in the card visual for team-wide feedback.
5. Use the matrix if you need to export the ratings list.

----------------------------------------------------------
Optional Improvements:
----------------------------------------------------------
- Add a date field to analyze rating trends over time.
- Include comments or qualitative feedback (if allowed).
- Add breakdown by feedback source (e.g., peer, manager).
- Share the report internally via Teams or SharePoint.

----------------------------------------------------------
Screenshot:
----------------------------------------------------------
![Dashboard View](dashboard_view.png)


----------------------------------------------------------
Notes:
----------------------------------------------------------
- This dashboard uses only names and ratings.
- Suitable for demo, self-evaluation, or internal feedback.
- No employee ID or personal data is included.

----------------------------------------------------------
Author:
----------------------------------------------------------
##  Author

Sayed Ibrahim

Data Analyst | Power BI Developer

Connect on [LinkedIn](https://www.linkedin.com/in/sayed-ibrahim-m-a70828239)

