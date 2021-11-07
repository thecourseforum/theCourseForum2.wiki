## How to Contribute
If you are part of theCourseForum engineering team, follow the instructions below to create a PR for your feature branch. If you are a UVA student and would like to contribute, contact one of the current contributors.

### Design Philosophies
- Thick models, thin views, thinner templates
    - most of the application logic should be in methods on model classes.*
        - this ensures that the code can be reused easily anywhere the model is used and is way easier to test.
    - furthermore, you should avoid placing logic in templates.
        - e.g. don't filter lists in templates, filter them in the views.
- DRY

*Unless it significantly affects performance.


### Directions
1. Create a new branch to do your work in off of the `dev` branch.
    - `git pull`
    - `git checkout dev`
    - `git checkout -B your_branch_name`
2. Make your changes!
3. Write unit tests and put them in `tcf_website/tests/`
4. Lint and test locally before commit:
    - `./precommit.sh`
    - Fix any problems indicated by tests or linting (Pylint, ESLint)
    - NOTE: if you have the precommit Git hook set up (step 8 of setup instructions), you don't need to manually run this, as it will be automatically done for you.
4. Stage your changes with `git add .`
5. Commit with `git commit -m "Add X feature."`
6. Push! `git push`
7. Make a PR (Pull Request) to merge your changes back into the `dev` branch.
8. Wait for all tests to pass on GitHub Actions (indicated by green checkmark).
9. Request an approver.
10. Wait to be approved and merged!


## Code Reviews
Here's a general run-down of how we review PRs (or how to review PRs yourself!)

### Things we look for:
- Passes all checks (Pylint, ESLint, Django tests)
    - This is basic - don't give a code review until the build is green
- The design philosopies detailed above
- Addresses all elements of issue
    - Pull branch and test locally for correctness and edge cases
- Documented functions (docstrings, inline comments, etc)
    - It should be immediately obvious to any dev what your code does
- No dead code
    - Remove unused functions and commented-out code
- Unit/integration tests as needed
- Performance - does it slow down the site?
    - Can check django-silk at http://localhost:8000/silk/ to compare performance before and after


### Resources
- [How to create a pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)
- **Nontechnical guide to code reviews:**
  1. [Getting a code review](https://mtlynch.io/code-review-love/)
  2. Giving code reviews ([Part 1](https://mtlynch.io/human-code-reviews-1/), [Part 2](https://mtlynch.io/human-code-reviews-2/))