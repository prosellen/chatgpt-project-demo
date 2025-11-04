# ChatGPT Project Demo

This repo contains the files related to the ChatGPT Project Demo. 

> 🚨 IMPORTANT: The files in this project are public files, taken from the EU website.  **Before starting a new ChatGPT project, make sure to get clearance to use the files and customer names in AI applications FIRST.**

## Background

The demonstration uses a public EU Invitation To Tender for ["Technical support for the development of the Animal Welfare Data Hub"](https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/75be3743-576f-4d09-b2c5-5f06d57b2998-CN?isExactMatch=true&amp;order=DESC&amp;pageNumber=1&amp;pageSize=50&amp;sortBy=startDate) taken from the "EU Funding & Tenders Portal".

> Depending on when you read this, the link might not longer work. You will still be able to run the demo, as the necessary files are part of this repo. See below.

## Prerequisites

You will need a ChatGPT account with an active subscription plan that supports projects (Plus, Pro, and Teams plans as of writing).

# How to use

## 0. Setup

### Create and configure the project

1. **Open ChatGPT and find “Projects.”**
   In the left sidebar on web (or  app), click **Projects**. 
   If you don’t see it, your account/plan may not have it yet.

2. **Start a new project.**
   Give it a clear name (e.g., “Animal Wellfare”). You can set an icon/color for quick visual ID - note: this is just visual and does not change the behavior of the chat.

3. **Add context so replies stay on-topic.**
   Inside the project, add what ChatGPT should know:

   * **Files:** drag in docs, decks, spreadsheets, PDFs.
     This context is reused across all chats in the project. 

4. **(Optional) Turn on Project-only memory.**
   In **More options** → set memory to **Project-only** so the assistant remembers details *only* inside this project (e.g., “budget is €50k”). Make sure Memory is enabled in Settings first.

6. **Bring past conversations into the project (optional).**
   From any existing chat, open the ••• menu → **Move to project** (wording may vary) to keep related threads together.


### Add context and files

1. **In your project, open the ••• menu in the top right corner and select "Instructions"**
   Write or paste the inscrtictons (tone, goal, constrains).  
   Examples of a [long version](./project%20instructions%20-%20long%20version.md) and a [short version](./project%20instructions%20-%20short%20version.md) are part of this repo.

2. **On the top of the project, click on "Files" to add new files**
   You can find the files in the [./documents](./documents/) folder or download.

Both instructions and files will become context and will be reused in all chats of the project.

## 1. Run a basic overciew of the documents

To get a general overview, open a new chat in the "Animal Wellfare" project created earlier.
Then, run these prompts to gather a get an overview of the project.

```prompt
Summarize the main purpose and objectives of this EFSA tender.
```

```prompt
Extract all deadlines and display in a table.
```

```prompt
List the high-level deliverables.
```

Now, lets sum up the points in a digestiable manner:

```prompt
Rewrite for executives in 10 bullets.
```

### Expected outcome

You should now have an overview of the project.

## 2. Get a project management perspective

**Open a new chat** in the same project and let's get a project management perspective on the project:

```prompt
Based on the tender docs, create a high-level implementation timeline for delivery.
```

```prompt
Convert this timeline into a Gantt-style schedule.
```

```prompt
Create a submission checklist.
```

To wrap it up, create an email to inform the team

```prompt
Draft an internal email summarizing key points + deadlines.
```

Additionally, you can also create some ideas for possible clarifications

```prompt
Suggest 5 clarification questions we might submit.
```

## 3. Get a developers perspective

To get a developers view, you can open a **another new chat** in the project and try some or all of these prompts:

```prompt
Extract all technical system requirements from the uploaded tender documents and group them by category (data, integration, security, infrastructure, visualization, delivery).
```

```prompt
Generate a high-level architecture for the platform.
```

```prompt
Using the extracted requirements, propose a high-level technical architecture for the Animal Welfare Data Hub.
Include:

- Data ingestion / validation
- Storage + catalogues
- Integration layer / APIs
- Analytics + BI layer
- Authentication / RBAC
- Optional tech stack recommendations.
```

```prompt
Recommend a list of AWS resources required for the infrastructure 
```

To wrap it all up, get a glimps of what an API might look like

```prompt
Draft a snippet of an OpenAPI spec  
```

# Conclusion

This example should demonstrate how you can use a project with different chats to highlight different aspects of an initiative.
push