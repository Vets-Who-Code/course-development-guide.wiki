## Overview
The content strategy for writing Training Performance Objectives (TPOs) can be found in the  [CONTENTS section of the README Template](https://github.com/Vets-Who-Code/course-development-guide/wiki/Template---Base-README.md#introduction). We add TPOs to a base learning path's Github repo as issues. Those issues will get vended to students as a part of their student repo during the registration process. We write TPOs is sourced from the Army's Task, Conditions, Standards format.

![image](https://user-images.githubusercontent.com/24581531/205513119-f04a2122-bd2b-456f-b9a4-e9453c85d606.png)

**Reference the below as a template:**

```
| **Task** | {{task-verb}} {{task-definition}} |
| - | - |
| **Conditions** | ${task-condition} |
| **Standards** | ${standards-list} |

## References
-
```

Github Markdown doesn't natively support Markdown lists in a table. To write the Standards list in the table we are using the custom built [html md list converter](https://codepen.io/axecopfire-the-sasster/pen/ZERmYLz).

Here are some guides on writing TPOs
- [Basic Intsructor Training Course](http://www.tlcsem.com/binstrobj.htm)

## Example TPO:

# HTML Qualification

| **Task:** | Demonstrate the ability to build a web page with nested HTML. |
| - | - |
| **Conditions:** | This Github repository is downloaded locally and loaded into vs-code. |
| **Standards:** | In the PR create a HTML webpage with the following: <ul><li>three different types of headings</li><li>At least two paragraphs with at least three different kinds of inline elements</li><li>A `br` and a `hr`</li><li>A header and footer</li><li>Two different `section`s</li><li>An unordered list of at least three items</li><li>An anchor tag with a link</li><li>A Form with a `textarea`, three types of `input`s` and a button </li><li>A table with three columns and three rows with a header, body, and footer</li></ul> |

## Notes:
- Create a Pull Request (PR) to this Github Repo and assign the `web-qualifed` team. 

## References
- [Getting to know HTML](https://learn.shayhowe.com/html-css/getting-to-know-html/)
- [Building Forms](https://learn.shayhowe.com/html-css/building-forms/)
