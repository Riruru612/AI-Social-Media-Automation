# AI Social Media Automation Workflow using n8n

## Final Selection Round Assignment

This project is a complete end-to-end AI-powered social media automation workflow built using n8n.  
The workflow automates content generation, AI image creation, multi-platform posting, logging, and error handling.

---

# Project Goal

The workflow performs the following tasks:

- Takes a topic/campaign brief as input
- Uses Gemini AI to generate:
  - Platform-specific captions
  - Hashtags
  - CTA (Call-To-Action)git init
  - AI image prompt
- Generates AI images using Pollinations AI
- Creates platform-specific content for:
  - LinkedIn
  - Facebook
  - Instagram
  - YouTube
- Automatically posts/schedules content to at least 2 platforms
- Logs all generated outputs into Google Sheets
- Implements error handling and failure logging

---

# Features

## AI Content Generation
- Platform-specific captions
- AI-generated hashtags
- CTA generation
- AI image prompt generation

## AI Image Generation
- Automated image generation using Pollinations AI
- Binary image handling for social media uploads

## Multi-Platform Posting
- LinkedIn automated posting
- Facebook automated posting

## Logging & Monitoring
- Google Sheets success logging
- Error logging system
- Timestamp tracking

## Error Handling
- IF-condition based validation
- Failure logging workflow
- Continue-on-fail handling

---

# Workflow Architecture

## Main Workflow

```text
User Input
    ↓
Gemini AI Content Generation
    ↓
Generate AI Image
    ↓
IF Condition (Error Handling)
   ↙                 ↘
Success            Failure
   ↓                   ↓
Parse Content      Error Logs Sheet
   ↓
LinkedIn Posting
Facebook Posting
   ↓
Google Sheets Logging
```

---

# Technologies Used

- n8n
- Google Gemini API
- Pollinations AI
- LinkedIn API
- Facebook Graph API
- Google Sheets API

---

# Deliverables Included

## 1. n8n Workflow JSON
Location:
```text
/workflow/ai-social-media-automation-workflow.json
```

## 2. API Setup Documentation
Included inside this README.

## 3. Test Cases
Included below.

## 4. Screenshots & Demo
- Screenshots available in `/screenshots`
- Demo video link provided below

## 5. Final Notes / Limitations
Included below.

---

# API Setup Documentation

## Gemini API

### Purpose
Used for:
- AI caption generation
- Hashtag generation
- CTA generation
- AI image prompt generation

### Steps
1. Open Google AI Studio:
   https://aistudio.google.com/

2. Sign in with Google account

3. Create a new API key

4. Copy the generated API key

5. In n8n:
   - Add Gemini credentials
   - Paste API key
   - Select Gemini model for content generation

### Models Used
- Gemini 2.5 Flash
- Gemini AI text generation models

---

## Pollinations AI

### Purpose
Used for:
- AI image generation

### Steps
1. Pollinations AI does not require OAuth setup

2. Image generation performed using HTTP Request node

3. Image generated dynamically using:
   - AI-generated image prompts
   - Pollinations image endpoint

### Endpoint Used

```text
https://image.pollinations.ai/prompt/
```

### Notes
- Binary image handling was enabled inside n8n
- Continue-on-fail handling implemented for API queue failures

---

## LinkedIn API

### Purpose
Used for:
- Automated LinkedIn posting

### Steps
1. Create LinkedIn Developer App:
   https://www.linkedin.com/developers/

2. Create a LinkedIn Company Page

3. Configure application permissions

4. Enable:
   - Share on LinkedIn
   - Sign In with LinkedIn

5. In n8n:
   - Add LinkedIn credentials
   - Authenticate using OAuth2
   - Connect organization account

### Permissions Used
- w_member_social
- profile
- email

### Notes
- Organization posting was used for automation
- Image upload handled using binary image data

---

## Facebook Graph API

### Purpose
Used for:
- Automated Facebook posting

### Steps
1. Open Meta Developers:
   https://developers.facebook.com/

2. Create a new Facebook Developer App

3. Add:
   - Facebook Login for Business

4. Generate Page Access Token using:
   - Graph API Explorer

5. Enable permissions:
   - pages_manage_posts
   - pages_read_engagement
   - pages_show_list
   - public_profile

6. In n8n:
   - Add Facebook Graph API credentials
   - Paste Page Access Token

### API Configuration
- Method: POST
- Edge Used: photos
- Binary image upload enabled

---

## Google Sheets API

### Purpose
Used for:
- Success logging
- Error logging

### Steps
1. Connect Google account in n8n

2. Configure Google Sheets node

3. Create:
   - Success Logs sheet
   - Error Logs sheet

4. Configure append-row operations

### Logged Data

#### Success Logs
- Topic
- Captions
- Hashtags
- CTA
- Image URL
- Timestamp

#### Error Logs
- Failed topic
- Error message
- Failure timestamp

---

# Error Handling Configuration

## Implementation
Error handling implemented using:
- IF node validation
- Continue On Fail setting
- Error logging sheet

## Workflow Logic

```text
Generate AI Image
        ↓
        IF
      ↙    ↘
   TRUE   FALSE
     ↓       ↓
 Success   Error Logs
```

## Failure Scenarios Handled
- Image generation failure
- API queue overload
- Missing binary image data
- Invalid API response

---

# Test Cases

| Test Case | Input Topic | Expected Result | Actual Result | Status |
|------------|-------------|----------------|---------------|--------|
| TC1 | AI-powered resume screening for recruiters | AI captions + image + LinkedIn/Facebook posts | Successfully generated and posted | PASS |
| TC2 | AI automation for startups | Platform-specific captions and AI image generation | Successfully executed | PASS |
| TC3 | Invalid image endpoint simulation | Error should be logged in Google Sheets | Error logged successfully | PASS |

---

# Google Sheets Logging

## Success Logs
Stores:
- Topic
- Captions
- Hashtags
- CTA
- Image URL
- Timestamp

## Error Logs
Stores:
- Failed topic
- Error message
- Failure timestamp

---

# Screenshots

Screenshots are available in the `/screenshots` folder.

Included screenshots:
- Workflow Overview
- AI Content Generation
- AI Image Generation
- LinkedIn Posting
- Facebook Posting
- Google Sheets Logs
- Error Handling Workflow

---

# Demo Video

## Google Drive Demo Link

```text
https://drive.google.com/file/d/1TVgsvy0xzHAi9asDPJopExwAskfKcfiq/view?usp=sharing
```

---

# Final Notes / Limitations

- Pollinations AI may occasionally fail during high traffic or queue overload
- Facebook Graph API requires valid page permissions and access tokens
- LinkedIn organization posting requires admin access
- Free AI APIs may have rate limits and latency issues
- Generated content may require minor human review before production publishing

---

# Note on Leonardo AI Usage

Leonardo AI was initially planned for image generation as mentioned in the assignment requirements. However, during implementation, the platform required payment method verification and billing setup for API access, which prevented reliable access to the free-tier API during the assignment development period.

To ensure successful completion of the workflow within the deadline, Pollinations AI was used as an alternative image generation service. The workflow architecture still fully supports AI-based image generation, binary image handling, automated social media posting, logging, and error handling.

Additionally, fallback handling and error logging were implemented to manage temporary image generation failures such as public API queue overloads.

---

# Assignment Requirements Checklist

## Must Have Requirements

- [x] Caption + hashtags + CTA
- [x] 1 generated image
- [x] Platform-specific captions
- [x] Posting/scheduling to 2 platforms minimum
- [x] Error handling + logging

---

# Repository Structure

```text
AI-Social-Media-Automation/
│
├── README.md
├── workflow/
│   └── ai-social-media-automation.json
│
├── screenshots/
│   ├── 01-form-input.png
│   ├── 02-workflow-overview.png
│   ├── 03-gemini-output.png
│   ├── 04-image-generation.png
│   ├── 05-if-condition.png
│   ├── 06-linkedin-post.png
│   ├── 07-facebook-post.png
│   ├── 08-success-logs.png
│   └── 09-error-handling.png
```

---
# Screenshots

## Form Input

![Form Input](screenshots/01-form-input.png)

---

## Workflow Overview

![Workflow Overview](screenshots/02-workflow-overview.png)

---

## AI Content Generation

![AI Content Generation](screenshots/03-gemini-output.png)

---

## AI Image Generation

![AI Image Generation](screenshots/04-image-generation.png)

---

## IF Condition / Error Handling Logic

![IF Condition](screenshots/05-if-condition.png)

---

## LinkedIn Post Node Execution

![LinkedIn Post Node](screenshots/06-linkedin-post-node.png)

---

## Facebook Post Node Execution

![Facebook Post Node](screenshots/07-facebook-post-node.png)

---

## Google Sheets Success Logs

![Google Sheets Success Logs](screenshots/08-success-logs.png)

---

## LinkedIn Generated Post

![LinkedIn Generated Post](screenshots/09-linkedin-post.png)

---

## Facebook Generated Post

![Facebook Generated Post](screenshots/10-facebook-post.png)

---

# Author

Developed as part of the Final Selection Round Assignment for AI Social Media Automation using n8n.