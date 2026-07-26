## Overview
This GitHub repository contains an n8n workflow designed to automate the process of generating and publishing blog articles on trendfits.net. The workflow uses a combination of Google Sheets, AI models, and WordPress API to create, enhance, and publish content.

## How It Works
1. **Trigger from Google Sheets**: The workflow starts when a new row is added to a specified Google Sheet, indicating a new topic to be written about.
2. **Conditional Check**: An `If` node checks if the status in the Google Sheet is set to 'Enabled'. If so, the workflow proceeds; otherwise, it stops.
3. **Generate Featured Image Prompt**: An AI agent generates a prompt for creating a high-quality featured image based on the article's content.
4. **Create Featured Image**: The generated prompt is used to create a featured image using an AI model, which is then uploaded to the WordPress site.
5. **Generate Article Content**: Another AI agent generates the full article content, including title, body, and keywords, following a strict structure and style guide.
6. **Humanize Content**: The AI-generated HTML content is rewritten by another AI to make it more human-like and engaging.
7. **Generate Inline Images**: Additional inline images are generated and uploaded to complement the article sections.
8. **Post Article**: The final article, complete with images and formatted content, is published to the WordPress site.
9. **Update Google Sheets**: The Google Sheet is updated to reflect that the article has been completed and published.

## Nodes & Tools Used
- **Google Sheets Trigger**: Triggers the workflow based on changes in a Google Sheet.
- **If**: Conditional logic to check if the article should be processed.
- **AI Agents (OpenAI, Alibaba Cloud)**: Generate prompts, content, and images.
- **Convert to File**: Converts data to a file format suitable for uploading.
- **HTTP Request**: Uploads images and posts the article to WordPress.
- **Code**: Custom JavaScript code to process and format the content.
- **Sticky Notes**: Visual aids to document the workflow steps.

## Prerequisites
- **n8n**: Installed and running instance of n8n.
- **Google Sheets API**: Access to a Google Sheet with topics to be written about.
- **WordPress Site**: A WordPress site with REST API access enabled.
- **API Keys**: OpenAI and Alibaba Cloud API keys for AI models.
- **Credentials**: Set up credentials for Google Sheets, HTTP Basic Auth, and AI services.

## Setup & Usage
1. Clone this repository.
2. Import the workflow into your n8n instance.
3. Configure the necessary credentials and API keys.
4. Update the Google Sheet with topics to be written about.
5. Run the workflow to generate and publish articles automatically.

## Use Cases
- **Content Creators**: Automate the creation and publishing of high-quality blog content.
- **SEO Specialists**: Enhance SEO by generating well-structured and keyword-optimized articles.
- **Blog Owners**: Save time and effort by automating the entire content creation and publishing process.