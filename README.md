# AI Resume Screening & HR Automation
n8n workflow: PDF CV upload -> text extraction -> Gemini screening -> Google Sheets -> email to HR.

## Setup
1. In n8n, create a workflow and choose Import from File: resume_screening_workflow.json
2. Gemini Model: add your API key and select a model.
3. Create a Google Sheet (tab Sheet1) with headers: Name, Email, Score, Matched Skills, Missing Skills, Reason
4. Save to Sheet: connect Google and paste the sheet URL.
5. Email HR: connect Gmail and replace your-email@example.com
6. Edit the job description inside AI Screening.
7. Test with fake CVs, then publish and use the Form production URL.

## Limitations
Demo project. AI scores can be wrong or biased, so HR makes the final decision. Use fake CVs only.


## Features
- CV attached to HR email
- Confirmation email to candidate

## Screenshots
![Workflow](workflow.png)
![Form](form.png)
![Sheet](sheet.png)
![Email](email.png)
