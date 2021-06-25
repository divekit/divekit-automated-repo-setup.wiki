# Setup & Run

1. Install NodeJs (version >= 12.0.0) which is required to run this tool. NodeJs can be acquired on the website [nodejs.org](https://nodejs.org/en/download/).

2. To use this tool you have to clone this repository to your local drive.

3. This tool uses several libraries in order to use the Gitlab API etc. Install these libraries by running the command ```npm install``` in the root folder of this project.

4.  a)  For local use only

    1. Copy the origin repository into the folder *resources/test/input*. If this folder does not exist, create the folder *test* inside the *resources* folder and then create the folder *input* in the newly created folder *test*
    2. The generated repositories will be located under *resources/test/output* after running the tool

    b)  For use with Gitlab:

    1. Navigate to https://git.st.archi-lab.io/profile/personal_access_tokens (if you are using the gitlab instance *git.st.archi-lab.io*) and generate an Access Token / API-Token in order to get access to the gitlab api
    2. Copy the Access Token
    3. Rename the file .env.example to .env
    4. Open .env and replace *YOUR_API_TOKEN* with the token you copied.
    5. Configure the source repository and target group in the config

5. Before you can configure or run this tool you have to copy all the example config files inside the *resources/examples/config* folder to the *resources/config* folder in order to create your own config files. If you want to change the standard behaviour you can configure this tool by editing the configs. See the chapter [Configuration](configuration) for a detailed explanation.

6. To run the application navigate into the root folder of this tool and run ```npm start```. The repositories will now be generated.