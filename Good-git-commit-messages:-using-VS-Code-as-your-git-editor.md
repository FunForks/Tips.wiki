Here is an explanation of the trick I showed you for using VS Code as the editor when you make a commit.

You first need to run the following command in your terminal:

`git config --global core.editor "code --wait"`

Then when you make a commit, you simply run...

`git commit`

... without any other arguments.

A file will be created at `.git/COMMIT_EDITMSG` and opened for you in VS Code. The actual commit will not occur until you close this file. The commit will be cancelled if you do one of the following:
* Close the file without saving it
* Delete all the contents, save it, then close it
* Type Ctrl-C in the Terminal window.

It's not exactly an .md file that you make. It's a regular text file. You can write whatever you like in it, but I like to use the MD-style bullet points. The accepted wisdom is to make the first line 50 characters or fewer, then leave a blank line, and write more details. A good convention is to use active verbs at the beginning of each line

For example:

```
Add randomize questions feature

* Create /src/tools/questions.js to centralize code for questions
* In App.js, import getRandomQuestions from /src/tools/questions.js
* Call getRandomQuestions to set the questions variable
* Add radio buttons in a HowManyQuestions component, to determine number of questions to ask
```

Later, when you run `git log`, you will see all your commit messages, from the most recent to the oldest, in the Terminal window. To break out of the log app, you need to press `Shift-Q` (to type a capital letter Q).

If you run `git log --oneline` you will see only the first line of the commit message that you entered, not the full message.