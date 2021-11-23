I showed you how to open the Development Tools JavaScript Console in a browser to test tiny pieces of code.

1. Open your browser
2. (Optional:) Navigate to `about:blank` to create an empty page
3. Open the Development Tools at the console pane: Ctrl-Shift-I

**You can run a similar console in a Terminal window, simply by running the command `node`.**

[Here is a more complete description](https://www.tutorialsteacher.com/nodejs/nodejs-console-repl) of the Read-Eval*-Print-Loop environment, or REPL.

Some of advantages of using the browser console are rather than the Terminal REPL are:

1. **Autocomplete**: you will see autocomplete suggestions as you are typing
2. **Eager evaluation**: the browser console will often show you the expected output of a command before you press Enter
3. **Mouse-friendly interface**: You can use the mouse to place the cursor where you want to insert text. (In the Terminal, you can only move the insertion point with the arrow keys.)
4. **Access to the DOM**: you can use functions like `document.querySelectorAll(".myClassName")` to get access to DOM elements on the current page

*"Eval" is programmer-speak for "evaluate", meaning "calculate the value of an expression".