
### Depth of the Tree
- Level 1 → `<html>` (root)
- Level 2 → `<head>` and `<body>`
- Level 3 → elements inside `<head>` and `<body>` (`meta`, `h1`, `p`, etc.)
- Level 4 → `<li>` elements inside `<ul>`

 So, the DOM tree has a total depth of **4**.

---

## 8. DOM Inspection

### 8.1 Checking the DOM Tree
1. Open the file **Lab1_Palestine.html** in Google Chrome.  
2. Press **F12** or right-click and choose **Inspect**.  
3. You can see the `<html>`, `<head>`, and `<body>` elements.  
4. The structure you see in the browser is the same as the one shown above.

### 8.2 Editing and Deleting Elements
1. In the **Elements** tab, double-click the `<h1>` text and change it to “Free Palestine!”.  
2. Right-click one `<p>` paragraph and select **Delete element**.  
3. You will see the changes right away on the web page.  
4. When you refresh the page, everything goes back to normal because the changes are not saved in the HTML file.

---
### Conclusion
The DOM tree of **Lab1_Palestine.html** has a depth of **4**.  
Using Chrome Developer Tools, we can see, edit, and delete elements directly from the DOM,  
but these changes only happen in the browser — they disappear when the page is refreshed.
