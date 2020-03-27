Thank you for contributing content to faq.coronavirus.gov. Here's some guidance on how to edit, update, and manage content on this site.

## Introduction
Our site is built in [Jekyll](https://jekyllrb.com/), a [static site generator](https://en.wikipedia.org/wiki/Static_web_page). The codebase is stored and managed in [GitHub](https://github.com/), and the site is published with [Federalist](https://federalist.18f.gov/).

## Structure
As a content manager for this site, you'll need to know where the content-related files are stored.

### Content files
Most of the content you will need to manage is stored in the `_content` directory (folder). Here are some general characteristics of the content files:

- formatted in [markdown](https://www.markdowntutorial.com/)
- stored in category subdirectories (more on that later)
- contain [front matter](https://jekyllrb.com/docs/front-matter/)

#### Front matter
Each content file must have front matter for the site to work properly. Here's an example:

```
---
title: What steps can my family take to reduce our risk of getting COVID-19?
category: keeping-home-safe
layout: post
date: March 20, 2020
source: CDC
promoted: false
source_url: https://www.cdc.gov/coronavirus/2019-ncov/faq.html#anchor_1584388242595
excerpt: Keeping your home safe
---
```
Characteristics of front matter:
- [yaml format](https://yaml.org/start.html)
- must have three hyphens at beginning and end
- formatted as key/value pairs (`key: value`)

Here's how the front matter in content files works:
- `title`: The title, formatted as a question, that appears in the accordion on the site
- `category`: The category this content belongs to. The format must match the `name` key in the respective category markdown file. For example, the 'category' value in the example above must match the `name` value in the `keeping-home-safe.md` file located in the `_categories` directory.
- `layout`: Selects the layout for this content (as a content manager, you'll probably never change this).
- 'date`: The date that will appear as "Last updated" for each question.
- `source`: The source of the content (probably a government agency).
- `source_url`: The webpage that contains the source content.
- `promoted`: If set to `true`, this will move the content up the list of questions in each category. If only one markdown file is set to `true`, it will appear at the top of the list on its category page. If several files are set to true, they will sort alphabetically above those set to `false`. If none are set to `true`, the order will be alphabetical.
- `excerpt`: A field for entering concise descriptions of the content (we don't use this at the time of this writing)

Some content files have two sources. In those cases, there will be two source and source url keys. They can be referenced as `source_2` and `source_url_2`, respectively.

#### Adding a new content file
The easiest way to add a new content file is probably to copy an existing one, rename it, and edit the front matter. Then write or paste your content below the front matter (below the `---`). Format the content in markdown (or HTML, if required). Make sure there's an `.md` extension on the file name.

Add the new file to the appropriate category directory. If it's a new category, you'll need to add a directory for the category (more on that 👇) and move the file into the category directory. You'll also need to create a markdown file for the category in the `_categories` directory.

### Categories
Content is arranged into categories. Categories are referenced in the front matter of the content files (see 👆), but they also have their own markdown files. Every category must have a markdown file. Category markdown files are located in the `_categories` directory.

#### Front matter
Each category file must have front matter. Here's an example:

```
---
layout: category
name: rumors
title: "Rumor control"
owner: FEMA
homepage_order: 12
banner:
  display: false
  heading: "This is a place to place urgent information"
  content: "You can set this component to 'display: true' to show a banner at the top of the page."
---
```
Here's how the front matter in category files works:
- `layout`: Selects the layout for categories (as a content manager, you'll probably never change this).
- `name`: The category name that links category markdown files to content markdown files. The `name` in content markdown files for each category must match what's entered here for that category. The format should be lowercase, with multiple words separated by hyphens (computers appreciate this sort of thing). Here's another example: `parents-and-children`.
- `title`: The title of the category. This is what will show up on the webpage.
- `owner`: A place to enter the "owner" of the content for this category, probably a government agency.
- `homepage_order`: A number that represents the position of the category on the homepage. As of this writing, there are 16 options that can be ordered.
- `banner`: An alert banner that will show up on the category page, styled in yellow with an icon above the main content.
  - `display`: Set to `true` or `false`. The banner will show up on the page when set to `true`.
  - `heading`: Heading text, styled as a heading level 3 (`<h3>`)
  - `content`: This is content of alert that will show up under the alert heading.

### Homepage "promoted" content
The homepage of the site includes a prominent search bar, and below it, "Top Questions" and "promoted questions". This content is stored in the `_data` directory, in a file named `homepage_promotion.yml` file. The format of this file is the same as the front matter in the files described above (yaml).

#### Top questions
Here's the current state of the top questions on the homepage:
```
top_questions:
  - icon: stethoscope
    link: >-
      /symptoms-and-testing/#what-are-the-symptoms-and-complications-that-covid-19-can-cause
    question: What are the symptoms?
  - icon: test
    link: "/symptoms-and-testing/#should-i-be-tested-for-covid-19"
    question: Should I get tested?
  - icon: globe
    link: /spread/how-does-the-virus-spread
    question: How does it spread?
  - icon: group
    link: "/keeping-home-safe/#how-can-my-family-and-i-prepare-for-covid-19"
    question: How can we prepare?
  - icon: chart
    link: "/keeping-home-safe/#what-steps-can-my-family-take-to-reduce-our-risk-of-getting-covid-19"
    question: How do I reduce my risk?
  - icon: plane
    link: /travel
    question: Can I travel?
```
- Change the question text using the `question` key. 
- Change the link using `link`. This will be the file name without the `.md` extension and an opening forward slash (`/`).
- The `icon` is a simple description of the `SVG` icon for each top question, but these map to icon files in the `_assets` directory. If you need to change an icon, you may want to work with an engineer to add an icon for it if one doesn't already exist.

Changing the order of these top questions in this file will change the order on the homepage.

#### Promotion boxes
Here is the current state of the promotional boxes:

```
questions_box_1:
  questions:
    - link: /protect-yourself/am-i-at-risk-for-covid-19-in-the-united-states
      question: Am I at risk?
    - link: >-
        https://www.cdc.gov/coronavirus/2019-ncov/prepare/managing-stress-anxiety.html
      question: How can I manage anxiety and stress?
  title: How to protect yourself
  view_all_link: /protect-yourself/
questions_box_2:
  questions:
    - link: >-
        /symptoms-and-testing/what-are-the-symptoms-and-complications-that-covid-19-can-cause
      question: What are the symptoms of COVID-19?
    - link: "/symptoms-and-testing/should-i-be-tested-for-covid-19"
      question: Should I get tested?
  title: What to do if you feel sick
  view_all_link: /symptoms-and-testing/
```
The two boxes are marked as `question_box_1` and `question_box_2`. 

- Change the heading for each box by changing `title`.
- Change the text for each question with `question`.
- Change the link for each question with `link`, formatted as the file name (without `.md` extension) with a leading forward slash (`/`). Link to a category for the question with `view_all_link` (corresponds to "View all >>" link) at the bottom of each each box on the homepage.

Changing the order of the questions in this file will change the order in each box.

Indentation in `yaml` files is super important. Be sure to preserve the indentation in the file.
