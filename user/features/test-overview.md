# Test Overview

To give an overview on passed and failed tests of a repository a test overview page will be generated using the project *test-report-page-generator*. The generator is called within the ".gitlab-ci.yml" file in the *deploy* stage.

Passed tests will be shown in green color and failed tests in red color. It is possible to click on an red colored test to get the error stack trace and error message. This does not work if a test has the key word *hidden* in its name which marks the test as an hidden test. 

An example test overview page could look like this:

![](images/testseite.png)

The overview page's URL is depending on the URL of the repository which contains the test. The following example shows how a pair of URLs could be:

Repository URL: https://git.coco.study/staff/infrastructure/hiddentesting/example-repo_tests_group_1

Overview Page URL: https://staff.pages.coco.study/infrastructure/hiddentesting/example-repo_tests_group_1/