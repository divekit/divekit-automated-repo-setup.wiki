# Repository Overview

If you have the generation of the overview table enabled in the *repositoryConfig* the destination and the name of the overview table can be defined in the file *repositoryConfig* as well:

```json
{
    "overview": {
        "generateOverview": true,
        "overviewRepositoryId": 1018,
        "overviewFileName": "st2-praktikum"
    }
}
```

Given the config shown above a markdown file will be generated which includes a summary of all generated repositories and their members. After that the file will be uploaded to the configured repository:

| Group | Code Repo | Test Repo | Test Page |
| --- | --- | --- | --- |
| user1 | https://example.com/folder1/repo1 | https://example.com/folder1/tests/repo1 | https://pages.example.com/folder1/tests/repo1 |
| user2 | https://example.com/folder1/repo2 | https://example.com/folder1/tests/repo2 | https://pages.example.com/folder1/tests/repo2 |
| user3 | https://example.com/folder1/repo3 | https://example.com/folder1/tests/repo3 | https://pages.example.com/folder1/tests/repo3 |