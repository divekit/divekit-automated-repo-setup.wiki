# File Assignment

Although code and test files are separeted into two repositories the exercise only consists of one repository called the origin. It would be really troublesome if you would have to update two repositories all the time while creating a new exercise. Because of that there has to be a way to determine wheather a file has to be copied to the code project, the test project or both. If you want some files to only be copied to a specific repository you can express this behaviour in the filename.

- If the filename contains the string *_coderepo* the file will only be copied to the code repository.
- If the filename contains the string *_testrepo* the file will only be copied to the test repository.
- If the filename contains the string *_norepo* the file will not be copied to the repositories. This can be used to store config files from this tool directly in the origin repository.
- If the filename contains none of those the file will be copied to both repositories.