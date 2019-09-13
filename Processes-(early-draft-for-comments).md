# What to do, if you have an idea for a change
There are two possibilities:
* Textual with an issue
* Full formalized xsd change with pull request

# Keeping the documentation and the xsd in sync
For copyright reasons the full standards document can not be put here. We want all changes in the XSD also to be in the document at the same time.

# How to prepare a change request


## Continuous integration
Setting up Travis: https://help.github.com/en/enterprise/2.17/admin/developer-workflow/continuous-integration-using-travis-ci

> The prequisite is to create a continuous integration step. Software like travis works. You can see the stepup here:
>  https://github.com/NeTEx-CEN/NeTEx/blob/master/.travis.yml
> When a branch is submitted as pull request this code is ran, and it it basically states if all tests work. This forces the user to make a commit regarding an XSD change and the appropriate XML example.
> The branch remains unmerged until the branch works against the continuous integration step.
 
