# General

## Pull Requests (PRs)
Each PR should deal with one very specific change or piece of functionality.  One user story will typically align with a single PR, however it is possible that it may make more sense for multiple PRs if the story is larger.  One way to determine the number of PRs is to think about whether ALL of your changes have to be deployed at once, or if there is opportunity/reasoning/need for certain changes to be deployed in isolation.  If so, then multiple PRs may be warranted.

## Commits
The proper way to commit code into a codebase for a single PR is to break each addition/modification/deletion into bite-sized, logical chunks.  An entire user story and/or PR might be accomplishing one thing overall, but can and should be separated into multiple commits for two reasons:

1. It allows the code review process to be much simpler as each logical piece can be reviewed separately
2. It allows the possibility of isolating and/or reverting explicit changes in the future

## # Functional Quality：
Make sure that all of the functions are implemented and all of the Acceptance Criteria are checked/tested
* Unit testing (Dev, JEST)
* Regression Testing (Prod)
* Smoke Testing (Prod or/and Dev)
* The PR reviewers need to validate the functional quality and developers demo the functionality to the code reviewer when it’s needed.

# Structural Quality 
## Consistency:
### Commenting (optional): 
* Purpose
* Description 
## Naming conventions: camelCase, clear, and descriptive, enforce homogeneous naming conventions.
* New folders and files (kebab case)
* Functions, variables (camelCase)
* Enums (pascal case)
* [APIs](https://www.apollographql.com/docs/technotes/TN0002-schema-naming-conventions/)
* Class (pascal case)
* UI Components (pascal case)
## Version Control and Branching Strategies
* Branching (type/MondayTicketID-description, ex., enhancement/1234-new-profile-page)
* Commit messages (keep the commit message concise and to the point. A good commit message should be a brief summary of the changes)
> 1st line is the title to indicate what has been done with the ticket number and an imperative verb (ex., 0654 - IRP - Remove/move Impact Report Date)
> 2nd part the body to provide a brief explanation of why the change is needed or the problem it addresses (optional).


