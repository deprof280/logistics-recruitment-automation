# Automated Recruitment Workflow

An n8n workflow that automates candidate intake, experience categorization, and email communication for recruitment operations.

## Overview

This workflow eliminates manual sorting of job applications by automatically capturing candidate submissions from Google Forms, logging them in Google Sheets, categorizing applicants by experience level, and triggering automated email responses.

## Demo

- **Video Walkthrough:** [Watch on Loom](https://www.loom.com/share/cab1b4acf313410abe10e4f9d61bd63c)
- **Workflow Screenshot:** ![Recruitment Workflow](screenshots/workflow.png)

## How It Works

1. **Intake:** Captures new candidate submissions from Google Forms.
2. **Data Processing:** Logs and structures candidate details in Google Sheets.
3. **Categorization:** Routes and categorizes applicants based on experience bands.
4. **Communication:** Sends automated email follow-ups based on the candidate's category.

## Technologies Used

- **Workflow Automation:** n8n
- **Intake & Tracking:** Google Forms, Google Sheets
- **Communication:** Gmail

## Setup

1. Import `workflow.json` into your n8n instance.
2. Attach your own Google Sheets and Gmail credentials to the respective nodes.
3. Update the sheet ID and form trigger fields to match your own spreadsheet structure.
4. Test with a sample submission before activating.

## Security Note

All personal credentials and account-specific identifiers have been removed or replaced with placeholders.
