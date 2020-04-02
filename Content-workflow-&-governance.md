## Introduction

Here’s an overview of how content is being created and managed for faq.coronavirus.gov. We’ve included guidelines about:

* **Substance**: the content, whom it serves, and how it meets people’s needs
* **Structure**: how content is organized and categorized
* **Workflow**: processes, tools, human resources, and editorial guidelines 
* **Governance**: how strategic content decisions are made, including people, roles and responsibilities

## Substance

faq.coronavirus.gov is a knowledge base providing the general American public with information about coronavirus (COVID-19) from agencies across the U.S. government. The goal is to provide accurate, up to date information for the general public that:
* Is simple and easy to understand
* Answers their questions and concerns as directly as possible about coronavirus (COVID-19)
* Helps to reduce uncertainty and pain in a challenging time

**Content provided on this interagency website is:**
* Written as **questions and answers**
* Sourced from CDC, FEMA, and DHS content with future agencies expected **(and should not be edited without approval from the agency's content lead)**
* Text-based, with links to other resources
* Organized by topic (called `category`), such as prevention, steps to take if you’re sick, and managing personal impact (e.g., health, social, travel, work, family, school, etc.)

**NOTE: Source content should not be edited without authorization of our agency partner point of contact.** We can make editorial suggestions (for spelling, grammar, and plain language only) based on standards established in our [content strategy](https://docs.google.com/document/d/1P221TCrTu3N5QjOYAWR722TsEmFo_7TvQgg7R6j06Vc/edit#). These suggestions must be approved by our agency point of contact _**before**_ they are made.

## Structure

### Categories
Source content is organized into categories, which appear on the homepage. To see a complete list of the site's categories, [view our information architecture document](https://airtable.com/shropfcJPEPXfffxN/tblMFYJMuIRrR7W2c?blocks=hide).

**When considering categories, we recommend:**
* Keeping new categories to a minimum (more categories will negatively affect user experience)
* Making sure any new categories represent unique topics that aren’t already addressed on the site. 
* Using the homepage_order tag in the front matter of the category markdown file to make your category appear in the correct order on the homepage.

### Homepage content
Homepage content and design is organized in the following way:

* Search bar
* Selected, static “Top Questions” with corresponding icon
* Questions specific to “How to protect yourself” and “What to do if you are sick”
* A set of promoted questions (up to 3) that appear under each category with a link to view more.

**When updating homepage content, we recommend:**
* Prioritizing topics based on data about what people are searching for
* Promoting topics that people are most concerned with or need the most help to understand

## Governance

This site is an interagency joint effort. 

### Who is involved?

**Partner**
* **Agency Content Lead:** A point of contact (POC) from CDC, HHS, and FEMA (or other agencies wanting to add or update content to the site)who is responsible for sending the latest information and content to be added to FAQ site. They can also inform of edits and removals. They approve of all content changes regarding their source content. 

**GSA/ TTS (with contractor support)**
* **Content Duty Officer (rotating):** Work directly with the Agency Content Lead to accept content, make the content changes in a development environment (i.e., Github), and get approval sign-off. This includes editing and publishing content; working with engineering to ensure change updates to production 

* **Watch Officer:** Escalation point for agency POCs or internal team in cases where timeframe to respond to content updates is at risk. This is either a Chief of Staff level at TTS; or the Product Manager. Routine content and product feature requests will not require Watch Officer participation.

**Timeframes for making content updates**
* **Schedule.** Hours of operation 8:00 am ET - 8:00 pm ET
* **Content updates are triaged.** Requests are submitted throughout the day, addressed in batches, and should be made within two hours of submission.
* **Urgent requests.** Anything urgent sent after that window will need a Watch Officer; Content Duty Officer, and Engineering Officer

## Workflow

### Receiving and handling source content for update

**Prerequisites:**
* **Content must be text-based and written as questions and answers.** Content can have links to other resources but no images, infographics, or video.
* **If content is not in this format, we cannot add to the website.** 

### Updating source content in Github

**First thing first**

Familiarize yourself with our [content management guide](https://github.com/18F/cv_faq/wiki/Content-management-in-cv_faq). This shows you how content is set up and managed our Github repo.

**Make sure you have access to:**
* Project repo `cv_faq` in your local Github Desktop environment **(Working locally is the preferred method when entering content)**.
* Federalist account
* Markdown text editor (and this [18F Markdown Helper Guide](https://markdown-helper.18f.gov/))

**When making a content update, make sure:**
* Content exactly matches source content
* Content is under the appropriate category
* URL links work and send people to the right information
* No markdown formatting errors that appear on live website
* Links on the homepage direct to appropriate FAQ content pages
* Consistent with our content strategy guidance
* Any editorial changes (i.e., spelling, grammar, plain language) were approved by agency POC

**Steps for making updates:**
1. Content manager assigned to the issue makes the update. 
2. **Work locally in Github Desktop to enter content.** Create a new branch off of the most recent version of the `dev` branch. This is best practice as outlined in our [content management guide](https://github.com/18F/cv_faq/wiki/Content-management-in-cv_faq). 
3.  If editing content, make changes within the relevant markdown file and commit/push changes to the new branch you created.  If adding content, create a new markdown file and follow the same steps. **(Make sure the markdown file name is all lowercase)**
4. Create a pull request to merge the change into `dev` branch. Generate a preview link of the change (available once Federalist build is complete) and include in the pull request as a comment.
5. Assign an on-duty content strategist and/or engineer to review and approve the pull request. 
6. **If the content change you made is exactly what agency partner requested**, merge the approved pull request and ask an engineer to deploy/publish to production. 
7. **If the content change includes editorial changes that require approval by agency content lead**, keep the approved PR open and send the preview link of the changes to the agency content lead for review and approval. Alternatively you could merge the pull request and ask an engineer to deploy/publish the change to `demo` (staging environment) so you can share the link with the agency content lead.
8. Once approved, merge the pull request and ask an engineer to deploy/publish to production. 
8. Once changes are published, update the issue on the Github project board and notify the agency POC by sending an email with preview link.
9. Move issue to "Done" and close the issue.

**NOTE:** While the site is scheduled to automatically index every 30 minutes, notify the Search team (tag Dawn McCleskey) of any major content additions or deletions so that they can index new or updated pages and remove deleted pages from the index. This ensures that search results are properly returned. 

**TECHNICAL NOTE:** Wait until the DNS is propagated to index from the production domain.

 









 
