*question 5:
Explanation of using :focus and the blue border:
When you’re filling out a form on a website, it’s really important to know exactly which field you’re typing in. The :focus pseudo-class lets us target that active field.
By adding a thick blue border around the input when it’s in :focus, we help the user easily see where they are. This makes the form clearer and more pleasant to use.
It’s like the website is saying:
“Hey, look here! This is where you’re typing right now!”
This improves the user experience and helps prevent mistakes, especially on longer forms

*************************************************************************************************************************************************************************
*question6:
The h1 rule targets all <h1> elements and has low specificity because it’s just a simple type selector.
The footer h1 rule targets only the <h1> elements that are inside a <footer>. It uses a combined selector (type + descendant), which makes it more specific than just h1 alone.
In CSS, when two rules apply to the same element, the one with higher specificity wins.
So here, footer h1 is more specific than just h1, which is why the <h1> inside the footer gets a font size of 1.2em, while the others get 2em.