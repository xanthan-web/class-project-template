---
title: Instructions
layout: base
summary: What to make for this class, where it goes, and when it is due.
---

# Instructions for This Class

{: .lede}
This page says what to make and where it goes. How to work on the site itself is the same for every class, so it is written down once: [Add Your Work to a Class Site]({{ site.baseurl }}/docs/teaching/students) takes you from making your own copy of the site to handing in the finished page.

{% capture instructor_note %}
Each section below holds a prompt in *italics*. Replace each one with your own answer, then delete this note. [Run a Class Project]({{ site.baseurl }}/docs/teaching/) explains each decision, and what to set up before the first class.
{% endcapture %}

{% include typography/alert.html
  class="info"
  title="Instructor: this page is yours to write"
  heading-level=2
  text=instructor_note
%}

## What to make

*Describe the assignment in two or three sentences: what each student contributes, how long it should be, and how many images it needs. Leave the research and the grading to your syllabus.*

## Where the site lives

The site has two addresses. Step 1 of Add Your Work to a Class Site asks for the first.

- **The class repository**, where the files are kept: *its address on GitHub, such as `https://github.com/OWNER/REPOSITORY`*
- **The class website**, which is what readers see: *its address, such as `https://OWNER.github.io/REPOSITORY/`*

## Your folder

*Name the folder to copy, and say how to name the copy. For example: "Copy `essays/starter`, and rename the copy with your topic in lowercase words joined by hyphens, such as `green-chile-stew`."*

Everything you make goes inside that one folder. Leave every other file as it is, including the samples and other students' folders.

## The top of your page

Open `index.md` in your folder. The lines between the two `---` lines are the page's settings. Change only the text after each colon.

| Line | What to write |
|------|---------------|
| `title` | Your essay's title, in quotation marks |
| `summary` | One or two sentences about the essay. They appear on its card on the homepage |
| `thumbnail` | The image on that card: `images/` followed by the file's name |
| `header-image` | The wide image across the top of your essay, written the same way |
| `layout` | Leave this line as it is |

*Add any line of your own here. If it has to be typed a fixed way, such as a category, list the exact choices.*

## Writing and images

The page is plain text with a few marks for headings, emphasis, and links. [Typography]({{ site.baseurl }}/docs/reference/typography) shows them all.

Image files go in the `images` folder inside your own folder. To place one in the essay, copy an image block from a sample essay and change the file name and the caption.

*Say what a caption and a credit must include, and where images may come from.*

## Using AI

*State your policy for this assignment. For example: "You may ask an AI assistant to explain an error or to format an image block. The writing must be your own."*

## Handing it in

*Give the due date, and say where to hand in the address of the finished page.*

When your page is ready, open a pull request, as Step 3 of Add Your Work to a Class Site describes. *Say what its title and note should contain, such as your name and your essay's title.*

## Getting help

*Say who to ask, and where: a discussion board, office hours, an email address.*

When the site stops updating or an image will not show, [Troubleshooting]({{ site.baseurl }}/docs/reference/troubleshooting) covers the usual causes.
