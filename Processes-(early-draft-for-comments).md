# What to do, if you have an idea for a change
There are two possibilities:
* Textual with an issue
* Full formalized xsd change with pull request

# How to prepare a change request
* Make sure to check, that the change is not already in our issue pipeline
* Preferably we would like to get a full pull request that also works on the examples from you
* Only pack one change in one pull request
* Open an issue, if you only can describe the problem. Also here a proposal for the solution is prefered. Sometimes an issue needs to be discussed in an early stage, then also an issue is the right way to start the conversation.
* As we need to synchronize the documentation with the xsd, we certainly need an issue for that anyhow. Reference the pull request.

# Preparing a push-request
https://www.google.ch/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=2ahUKEwjIoLratc7kAhXjwAIHHaHpCfMQFjACegQIDBAG&url=https%3A%2F%2Fyangsu.github.io%2Fpull-request-tutorial%2F&usg=AOvVaw1pytuwEHL23Reyvoml2r6f

# Process for the integration of a pull request
* The different members of the SIRI subgroup will vote on the pull request. If necessary an update must be provided by the author. This can also concern the issue in the documentation.
* If ok, someone of the core group will accept the request and update the documentation at the same time.

# Minor releases and major releases
* Minor releases will be shown with a new letter (e.g. v2.0o). This should be non-breaking changinges.
* A version number in the second number is still minor. There should mainly be extensions and things that can easily adapted like enum (e.g. v.2.1a)
* A major release with a new version (e.g. v3.0a) contains breaking changes. 

# Keeping the documentation and the xsd in sync
For copyright reasons the full standards document can not be put here. We want all changes in the XSD also to be in the document at the same time.
## Continuous integration
Setting up Travis: https://help.github.com/en/enterprise/2.17/admin/developer-workflow/continuous-integration-using-travis-ci

> The prequisite is to create a continuous integration step. Software like travis works. You can see the stepup here:
>  https://github.com/NeTEx-CEN/NeTEx/blob/master/.travis.yml
> When a branch is submitted as pull request this code is ran, and it it basically states if all tests work. This forces the user to make a commit regarding an XSD change and the appropriate XML example.
> The branch remains unmerged until the branch works against the continuous integration step.
 
