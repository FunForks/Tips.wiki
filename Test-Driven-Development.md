#Test Driven Development

Test Driven Development (TDD) is not an official part of the DCI course, but many employers will consider that, if you have experience with TDD, you will be 

We all make mistakes when writing code. One approach to fixing mistakes is to assume that your code is correct, and when it fails to do what you expected, to start looking for the errors.

Test Driven Development starts with "looking for errors" when there is still no code at all. Here is the workflow:

1. Imagine one element of a new feature that you want to create
2. Create a test, to check that this new feature is working
3. Run the test. It will fail, because you haven't written any code for the new feature yet
4. Write some code for the new feature.
5. Run the test again
6. Keep repeating steps 4 and 5 until the test passes.

You write the tests so that they can be run automatically. As your project gets more and more complex, you will accumulate more and more tests. Perhaps a modification that you make to one feature will make a test for a different feature fail. Your automatic test suite will warn you of this, even before you test your application manually.

Here is an [article on Test Driven Development](https://www.agilealliance.org/glossary/tdd/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'tdd))~searchTerm~'~sort~false~sortDirection~'asc~page~1)) which you can use as a starting point for your own investigations.

When you do the Programming Basics: Basic Test, your work is checked using a TDD approach. A Node module called Jest is used to run a suite of tests on the output of the script that you write. The TDD tests are written before you write your answers.

Here is [a tutorial on creating tests with Jest](https://medium.com/@suvodeep4119/javascript-tdd-using-jest-9b535c6be7be).