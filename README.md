# AWS Timesheet System

A serverless employee timesheet management application built with **React and AWS**.

The system allows employees to record their working hours while managers can review staff timesheets and weekly totals.

## 🚀 Features

* Employee login and authentication
* Add daily start and finish times
* Automatically calculate working hours
* View weekly working hours
* Edit existing timesheet entries
* Manager view for staff timesheets
* Mobile-friendly React interface
* Serverless AWS backend

## 🛠️ Technologies Used

### Frontend

* React
* JavaScript
* HTML
* CSS
* AWS Amplify

### AWS Services

* AWS Cognito
* AWS Lambda
* Amazon API Gateway
* Amazon DynamoDB

## ☁️ Architecture

The application uses a serverless AWS architecture.

**User → React Application → Amazon Cognito → API Gateway → AWS Lambda → DynamoDB**

* **Amazon Cognito** handles user authentication.
* **API Gateway** provides REST API endpoints.
* **AWS Lambda** processes timesheet requests.
* **DynamoDB** stores employee timesheet records.
* **React** provides the user interface.

## 📋 How It Works

1. The employee logs in using their account.
2. They select the date of their shift.
3. They enter their start and finish times.
4. The application calculates the number of hours worked.
5. The timesheet is saved to DynamoDB.
6. Employees can view and edit their weekly records.
7. Managers can review staff timesheets.

## 📊 DynamoDB Data Structure

Each timesheet entry contains information such as:

```text
email
date
day
start
end
hours
weekStart
```

The employee email is used to identify the user and the date identifies the individual timesheet entry.

## 🔐 Authentication

User authentication is managed using **Amazon Cognito**.

This allows the application to securely identify users before they can access or update their timesheets.

## 🔮 Future Improvements

* Timesheet approval workflow
* Monthly reports
* CSV/PDF export
* Manager analytics dashboard
* Email notifications
* Improved role-based permissions
* Automated deployment using CI/CD

## 📸 Screenshots

Screenshots of the application will be added here.

## 👩‍💻 Author

**Manisha Shrestha**

Cloud Computing Graduate | AWS | React | JavaScript | Aspiring Cloud Engineer
