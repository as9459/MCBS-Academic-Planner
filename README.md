
# MCBS Academic Planner

### Academic Progress, Degree Audit & Semester Planning

**Designed and developed by Ayoub Al-Habsi**

MCBS Academic Planner is an independent academic planning tool created to help students at the Modern College of Business and Science (MCBS) understand their academic progress, organize their courses, monitor degree requirements, and plan their upcoming semesters.

The project aims to make academic planning easier, clearer, and more organized by bringing important academic information together in one dashboard.

---

## About the Project

Planning an academic journey can be challenging. Students need to keep track of completed courses, remaining requirements, credit hours, prerequisites, GPA, and future semester options.

I created MCBS Academic Planner to provide a practical way to organize this information and help students make more informed academic decisions.

My hope is that this tool will help students:

- Understand where they stand in their academic journey.
- Identify the courses and requirements they still need to complete.
- Plan upcoming semesters more effectively.
- Avoid overlooking prerequisite requirements.
- Monitor their earned credits and academic progress.
- Build a clearer picture of their path toward graduation.

## Features

### 1\. Academic Progress Dashboard

- View an overview of academic progress.
- Monitor earned credits and remaining credits.
- Track in-progress and projected credits.
- View calculated academic level.
- See degree completion progress.

### 2\. Student Profile

- Edit student information.
- Update student name, student ID, program, and academic advisor.
- Set the total credit requirement for the degree.
- View the calculated academic level.

### 3\. Degree Audit & Course Management

- View the course catalogue grouped by academic category.
- Distinguish between required and optional courses.
- Search for courses by course code or title.
- Update course status.
- Edit course credit hours and grades.
- Track completed, in-progress, planned, failed, and not-started courses.
- Hide less-preferred courses and restore them when needed.

### 4\. Semester Planning

- Organize courses into current and future semesters.
- Add additional semesters to the study plan.
- Add eligible courses to semester plans.
- Track courses currently in progress.
- Review course eligibility for upcoming semesters.
- View planned courses across different semesters.

**Important:** Eligibility for the next semester can assume successful completion of current in-progress courses. This is a planning assumption, not confirmation of a final grade or official registration eligibility.

### 5\. Course Prerequisite Map

- Explore course sequences and prerequisite relationships.
- View prerequisite dependencies in a tree structure.
- Support alternative prerequisite paths using `OR`.
- Support multiple prerequisites within a group.
- Distinguish required and optional courses.
- Show or hide optional courses in the prerequisite tree.

### 6\. Grade & GPA Tracking

- Display the grade scale used by the planner.
- Calculate GPA from completed letter-graded courses.
- Track GPA credit hours and quality points.
- Include transfer and exempt credits in earned credits while excluding them from GPA calculations.

### 7\. Academic Recommendations

- View remaining degree credits.
- Review the calculated academic level.
- See projected credits if in-progress courses are passed.
- Identify required courses that have not yet been completed or scheduled.
- Receive general academic planning recommendations.

### 8\. Save, Import & Export

- Save planner data locally in the browser.
- Restore previously saved data.
- Export an academic backup.
- Import a previously exported backup.
- Preserve student profile, course records, semester plans, and hidden course information through the backup workflow.

### 9\. Academic Progress Report

- Generate a separate academic progress report.
- Review student information and academic summary.
- View degree requirements and course audit information.
- Review semester planning information.
- Print the report.

### 10\. Responsive Interface

- Designed to work on desktop and mobile screens.
- Organized dashboard layout.
- Expandable sections for detailed academic information.

---

## How to Use

1. Open the Academic Planner.
2. Review or edit your student profile.
3. Check the degree audit and course catalogue.
4. Update course grades, credit hours, and statuses to match your academic record.
5. Review your earned credits and academic progress.
6. Add courses to your current or future semester plans.
7. Review prerequisite requirements before planning courses.
8. Use the GPA and academic recommendations sections to understand your progress.
9. Save your changes or export a backup for future use.
10. Generate a printable academic progress report when needed.

## Installation & Usage

The planner is a browser-based application.

To run it locally:

1. Download or clone this repository.
2. Open the project folder.
3. Open the main HTML file in a modern web browser.

No database or server-side installation is required for the local browser-based workflow.

### Repository Structure

text

```text
MCBS-Academic-Planner/
│
├── index.html
├── student_info.js        # Include only if used by your version
└── README.md
```

The main page contains the HTML, CSS, and application JavaScript.

**Note:** The current HTML references `student_info.js`. If that file is part of your project, include it in the repository in the same directory as `index.html`. Review it before publishing and do not expose private student information.

## Data Storage & Privacy

- Academic planner data is saved in the browser's local storage.
- Data is associated with the browser and device being used.
- Clearing browser data or changing devices may affect access to locally saved information.
- Export backups regularly if you want to preserve your academic plan.
- Imported backup files can contain personal academic information. Keep them private.
- Do not publish student IDs, grades, personal records, or private backup files in this repository.

The project does not require a personal student account or a central application database for its local planning workflow.

## Important Disclaimer

MCBS Academic Planner is an independent student-developed project.

It is not an official MCBS application, registration platform, or degree-audit authority.

The planner is intended for academic organization and personal planning only.

Course availability, prerequisites, degree requirements, credit values, grades, and graduation conditions may change. Calculations and prerequisite checks are advisory and should not be treated as official academic decisions.

Students should always verify their academic records, course offerings, registration eligibility, and graduation requirements with MCBS and their academic advisor.

The planner does not register students for courses or guarantee course availability.

## Project Goals

My goal in developing this project is to provide students with a useful academic planning resource that helps them:

- Become more aware of their academic progress.
- Plan their studies with greater confidence.
- Understand course dependencies.
- Reduce confusion when organizing future semesters.
- Make better-informed academic planning decisions.
- Take a more active role in managing their academic journey.

I hope this project will be useful to MCBS students and contribute positively to their academic experience.

## Developer

**Ayoub Al-Habsi**

Creator and developer of MCBS Academic Planner.

This project was independently developed with the aim of supporting students through better academic organization and planning.
