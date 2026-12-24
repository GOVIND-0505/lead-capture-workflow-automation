# Lead Capture & Workflow Automation System

An automated lead management workflow built using n8n, Fillout, Google Sheets API, and Gmail API. The system captures form submissions, processes incoming data, stores lead information in Google Sheets, and sends automated email confirmations to users.

## 1. Project Overview

The Lead Capture & Workflow Automation System is designed to simplify and automate the lead collection process.

It integrates a Fillout form with an n8n automation workflow to capture incoming submissions, organize the collected information in Google Sheets, and send personalized confirmation emails through Gmail.

The entire process runs automatically without requiring manual data entry or email handling.

Primary Objective: Build a lightweight, reliable, and scalable lead capture system using workflow automation and API integrations.

## 2. Problem Statement

Manually collecting and managing leads can create several operational challenges:

- Repetitive data entry and administrative work.
- Delayed responses to form submissions.
- Increased chances of human error.
- Scattered lead information across different platforms.
- Difficulty maintaining an organized lead database.

This project addresses these challenges by connecting form submissions, spreadsheet storage, and email communication into a single automated workflow.

## 3. Key Features

- Automated Lead Capture: Captures form submissions through an HTTP POST webhook.
- Real-Time Data Processing: Receives and processes incoming form data through n8n.
- Automated Data Storage: Appends submitted information to Google Sheets.
- Automated Email Notifications: Sends personalized confirmation emails through Gmail.
- API Integration: Connects multiple services through their respective APIs and OAuth2 authentication.
- Structured Data Mapping: Maps incoming form fields to corresponding spreadsheet columns.
- Self-Hosted Execution: Runs locally using Docker and n8n.

## 4. Workflow Architecture

The system consists of three connected automation nodes:

       Fillout Form
             |
             v
       n8n Webhook
         (POST)
             |
             v
       Google Sheets
       (Append Row)
             |
             v
           Gmail
    (Send Confirmation)

### Workflow Execution

Step 1 – Form Submission

Users submit their details through a Fillout form.

Step 2 – Webhook Trigger

The n8n webhook receives the incoming HTTP POST request containing the submitted information.

Step 3 – Data Processing

The incoming JSON payload is processed, and the required fields are mapped to their corresponding spreadsheet columns.

Step 4 – Google Sheets Integration

The Google Sheets node automatically appends a new row containing the submitted lead information.

Step 5 – Gmail Integration

The Gmail node generates and sends a personalized confirmation email to the submitted email address.

### Data Mapping
```

Form Field                 Google Sheets Column 

Submission Time                Timestamp 
Full Name                      Full Name 
Email                            Email 
Phone Number                  Phone Number 
Job Title                      Job Title  
Company Name                  Company Name 
Company Size                  Company Size 
Requirements                  Requirements 
```

## 5. Technologies Used
```
Technology                     Purpose 

n8n                          Workflow automation and orchestration 
Docker                       Local hosting and containerization 
Fillout                      Form creation and lead collection 
Google Sheets API            Automated lead storage 
Gmail API                    Automated email notifications 
Google Cloud OAuth 2.0       Authentication and authorization 
ngrok                        Public webhook access during local development 
JSON                         Data exchange and workflow configuration 
```
## 6. Installation & Setup

### Prerequisites

- Docker Desktop
- n8n
- ngrok account and installation
- Google Cloud project
- Google account with access to Google Sheets and Gmail
- Fillout account

### Step 1 – Start n8n Using Docker

Create a persistent Docker volume:

```
docker volume create n8n_data
```

Run the n8n container:

```
docker run -d --name n8n --restart unless-stopped -p 5678:5678 -e GENERIC_TIMEZONE=Asia/Kolkata -e TZ=Asia/Kolkata -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Open n8n in your browser:

```
http://localhost:5678
```

### Step 2 – Configure ngrok

Start the ngrok tunnel:

```
ngrok http 5678
```

Use the generated public HTTPS URL to expose the local n8n webhook to Fillout.

Keep Docker and the ngrok tunnel running while testing external form submissions.

### Step 3 – Configure Google Cloud APIs

Create a Google Cloud project and enable:

- Google Sheets API
- Google Drive API
- Gmail API

Create an OAuth 2.0 Client ID with the application type set to Web application.

Configure the following authorized redirect URI:

```
http://localhost:5678/rest/oauth2-credential/callback
```

Add your Google account as a test user if the OAuth application is in testing mode.

### Step 4 – Import the Workflow

1. Open n8n.
2. Select the workflow import option.
3. Import the JSON file from the workflow directory.
4. Open the Google Sheets and Gmail nodes.
5. Configure your own Google OAuth credentials.
6. Select your Google Spreadsheet and worksheet.
7. Verify the column mappings.

### Step 5 – Configure the Webhook

1. Open the Webhook node.
2. Copy the Test URL.
3. Add the URL to your Fillout form's webhook integration.
4. Click Listen for test event in n8n.
5. Submit a test form and verify the incoming data.

For production execution, publish the workflow and configure Fillout with the Production URL.

## 7. Workflow Execution Screenshots

The following screenshots demonstrate the working automation system.

### Fillout Form – Personal Information

![Fillout Form - Personal Information](screenshots/form-personal-details.png)

### Fillout Form – Company Information

![Fillout Form - Company Information](screenshots/form-company-details.png)

### Workflow Overview

![n8n Workflow Overview](screenshots/workflow-overview.png)

### Google Sheets – Automated Lead Storage

![Google Sheets Output](screenshots/google-sheets-output.png)

### Gmail – Automated Confirmation Email

![Gmail Confirmation](screenshots/gmail-confirmation.png)

## 8. Performance Metrics

The following results were observed during initial testing:

Metric                                     Observed Result 

Lead Capture Automation               100% automated in the tested workflow 
Average Execution Time                Approximately 2.4 seconds 
Data Synchronization                  Automatic 
Spreadsheet Operations                Append Row 
Email Notification                    Successfully tested 

The execution time is an observed result and may vary depending on network conditions, API response times, and the hosting environment.

These results represent initial functional testing rather than a formal load or scalability benchmark.

## 9. Future Improvements

Potential enhancements for future iterations include:

- Input Validation: Add validation and filtering for incoming form submissions.
- Error Handling: Introduce retry mechanisms and error notifications for failed executions.
- Duplicate Detection: Prevent duplicate lead entries.
- Advanced Notifications: Add internal team alerts and customizable email templates.
- Analytics Dashboard: Build a dashboard to monitor lead acquisition and conversion trends.
- Scalable Deployment: Deploy n8n on a persistent cloud infrastructure.
- Enhanced Security: Implement webhook authentication, access controls, and improved data protection.

---

Project Status: Successfully implemented and tested.

Author: Govind Chauhan
