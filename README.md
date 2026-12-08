# AI Email Assistant using n8n

An AI-powered Email Assistant built using **n8n, OpenRouter, and Gmail**. This project automates email analysis and helps users manage incoming emails more efficiently.

## Project Overview

The AI Email Assistant processes incoming Gmail messages using AI. It identifies email categories, detects priority, summarizes messages, filters spam, and generates suggested replies that are saved as Gmail drafts.

## Features

- **Email Classification:** Classifies incoming emails into relevant categories.
- **Priority Detection:** Identifies urgent and low-priority emails.
- **Email Summarization:** Generates short summaries of emails.
- **Main Request Extraction:** Identifies the main purpose of each email.
- **Spam Filtering:** Filters emails classified as spam.
- **AI Suggested Replies:** Generates professional email replies.
- **Gmail Draft Creation:** Saves suggested replies as drafts instead of sending them automatically.

## Technologies Used

- n8n – Workflow Automation
- OpenRouter – AI Model API
- Gmail – Email Integration
- JavaScript – Response Processing

## Workflow

1. Gmail Trigger receives a new email.
2. OpenRouter AI analyzes the email.
3. JavaScript processes the AI response.
4. The email information is used for classification and priority handling.
5. IF nodes handle conditions and spam filtering.
6. Gmail labels organize emails.
7. AI-generated replies are saved as Gmail drafts.

## Setup Instructions

1. Import the exported workflow JSON into n8n.
2. Connect your Gmail account using n8n credentials.
3. Configure your OpenRouter API connection.
4. Check the workflow settings and node connections.
5. Test the workflow using a new email.
6. Publish the workflow to enable automatic execution.

## Important Note

This workflow creates Gmail drafts only. It does not automatically send emails.

Users should review AI-generated replies before sending them.

## Security

- Never share API keys or Gmail credentials.
- Configure your own credentials in n8n.
- Do not upload private email data or authentication tokens to GitHub.

## Project Purpose

This project was built as a practical learning experience to explore AI automation, workflow development, API integration, and email management using n8n.

---

**Created as an AI Automation Project.**
