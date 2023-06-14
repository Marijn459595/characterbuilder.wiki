# You design and implement a (semi)automated software release process that matches the needs of the project context.

## Design and implement

You design and implement a continuous integration and deployment solution (using e.g. GitLab CI and Docker).

# Evidence

The frontend, which is hosted using Vercel, has automatic deployment. When the main branch is updated, this will automatically redeploy to Vercel, keeping the website up-to-date.

I have written a series of tests that test the website by simulating user inputs using the [react testing library](https://testing-library.com/docs/react-testing-library/intro/). There is however an issue with these tests that causes the GitHub CI to fail even though the website passes all tests. I have validated that the tests pass, but I keep getting an error code in GitHub. I have added Cypress, which is a different testing library. I have successfully implemented CI using this new library, but I have not rewritten my tests to use this new library.

To summarize: I have written tests for my website, and the website passes all of them. I do have CI on GitHub using a separate testing library, but this doesn't test the things my other tests test.