# Summary
This page is broken down into multiple sections where each of the sections describe a part of the portal. For example we have a section called Portfolio which is about the visitor aspect of the portfolio. What needs to be displayed there and what other requirements are there.

# Index
[1. Portfolio](#Portfolio)

# Portfolio

## Summary
The Portfolio is the main entry of the `thijmenbrand.nl` domain. this is what visitors see on its first glance. The portfolio is an interactive website where the visitor can see and iteract with little things, like custom mouse things and canvas elements.

## Requirements
The requirements are noted in MoSCoW method where the Must haves are the most important and are the first things that will be implemented. And the Won't haves are things that will not make it into the application for this version

**MUST**
* As a visitor I want to see essential information on the first page of the website - this essential information is a greeting, a few projects, and a way to contact me.
* As a visitor I want to be able to see more details of a project when I click on it.
* As a visitor I want to directly communicate through a web form.
* As a visitor I want to be able to download the resume from the website

**SHOULD**
* As a visitor I want to see blog posts
* As a visitor I want to be able to filter projects and blog posts
* As a visitor I want to be able to search for a specific blog post

## Defenitions
As stated in the requirements there are several things a user can see and do around the Portfolio. In this section those things will be highlighted a bit more

### Project
A project is a single thing I have made. This can be an application, website or other product. A project always has several properties. It for example must contain project title, a category and a front image. But ideally it contains a few more things. Here is the object a project describes
```
TABLE project (
  int id,
  string title,
  string category,
  string imageUrl,
  string? projectContentUrl,
)
```

# Portal
