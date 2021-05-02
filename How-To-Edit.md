This wiki is written in Github-Flavored Markdown, which is just a way of formatting text in a simple manner. You can 
also use a lot of HTML tags to add other things that you cannot do with Markdown.

You can edit any page on this wiki by clicking `Edit` in the top right corner of the page. You can and should edit the wiki to be up to date, specifically on projects you are working on. If you see an issue on a wiki page that is maintained by another person working on a different project, let them know and have them fix it. All edit history is stored in this wiki, so any changes can be recovered. This also means that if you ever put any sensitive data in the wiki and commit/save your changes, it is very difficult to remove that data. **Please avoid at all costs saving passwords or credentials on this wiki**, as it is very difficult to remove that from the version history. If you accidentally do this, please contact Garrit ([strenge.g@northeastern.edu](mailto:strenge.g@northeastern.edu)).

To add a new page, you would click the `New Page` button in the top right, and you can then add that page into the wiki by linking it in other pages and/or the sidebar by editing those pages (or the sidebar) and adding a link to this page. For instance, to link this page, you can use the absolute URL ([https://github.com/tuniklab/wiki/wiki/how-to-edit/](https://github.com/tuniklab/wiki/wiki/how-to-edit/)) or the name of the page (recommended). 

## Linking to Wiki Page

### Input:
```markdown
[This text links to the how to edit page using the title](how-to-edit)
```

### Output:
[This text links to the how to edit page using the title](how-to-edit)

*Note*:
- If there are spaces in your title, replace them with hyphens (`-`) (i.e. "how to edit" --> "how-to-edit")
- If there are capital letters in your title, replace them with their lowercase version (i.e. "How To Edit" --> "how-to-edit")

---

## Linking to External Page

### Input:
```markdown
[This text links to the MNL website](https://www.northeastern.edu/tuniklab/)
```

### Output:
[This text links to the MNL website](https://www.northeastern.edu/tuniklab/)

---

## Linking to Heading in a page

### Input:
```markdown
[This text links to the "Linking to Wiki Page" heading](#linking-to-wiki-page)
```

### Output:
[This text links to the "Linking to Wiki Page" heading](#linking-to-wiki-page)

*Note*:
- If there are spaces in your title, replace them with hyphens (`-`) (i.e. "how to edit" --> "how-to-edit")
- If there are capital letters in your title, replace them with their lowercase version (i.e. "How To Edit" --> "how-to-edit")

---

## Bulleted Lists

### Input: 
```markdown
- One
- Two
- Three
```
### Output:
- One
- Two
- Three

---
## Numbered Lists

### Input: 
```markdown
1. One
2. Two
3. Three
```
### Output:
1. One
2. Two
3. Three

---

## Tables
To make a table, I would recommend using [https://www.tablesgenerator.com/markdown_tables](https://www.tablesgenerator.com/markdown_tables), which generates them for your. A table like this will output to the following:

### Input: 
```markdown
| Column 1       | Column 2     | Column 3     |
| :------------- | :----------: | -----------: |
|  Cell Contents | More Stuff   | And Again    |
| You Can Also   | Put Pipes In | Like this \| |
```

### Output: 
| Column 1       | Column 2     | Column 3     |
| :------------- | :----------: | -----------: |
|  Cell Contents | More Stuff   | And Again    |
| You Can Also   | Put Pipes In | Like this \| |

## Formatting

### Input:

```markdown
**Bold**, *Italics*, ~strikethrough~
```

### Output:

**Bold**, *Italics*, ~strikethrough~

---


## Headings

### Input:
```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

### Output: 
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6

---

## Code (Inline)
### Input:
```markdown
A simple hello world program is: `print("Hello World!")`
```
### Output:
A simple hello world program is: `print("Hello World!")`

---

## Code (Block)

### Input:
~~~markdown
```python
def helloWorld():
    print("Hello World!")
```
~~~

### Output:
```python
def helloWorld():
    print("Hello World!")
```
---
