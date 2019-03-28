# Install Node.js and Vue

Follow the instructions here: [Installation of Vue CLI 3](https://cli.vuejs.org/guide/installation.html)

# Clone fopvue Repo

```git clone https://github.com/ferguman/fopvue```

# Create your local Vue project

```npm install```

```npm run serve``` - Check that you can run the development server. Goto http://localhost:8080 to confirm that the app is running ok.

# Create your local environment variable files.

We will create files to hold configuration settings such as the URL of the API server.  The files are not stored in github because the information they hold is specific to each user's infrastructure.  Note that each time you change the contents of these files you must re-run ```npm run serve``` in order incorporate the new values into a new build.  Also you must store arrange for the backup and management of these files outside of the github repo.

```touch .env.development.local``` - Create a non-tracked file (indicated by the "local" in the name) for development builds.

```touch .env.staging.local``` - Create a file for each hosting platform that you wish to build for.  You may or may not have a staging environment or you QA people may insist on calling the staging environment "qa" or "viper".

```touch .env.production.local```

Add the following line to each file VUE_APP_API_BASE_URL=[url of your API]. Where you supply the value of [url of your API] e.g. https://www.freebackrubs.com:8080/api

For more information on modes see [[Modes and Environment Variables|https://cli.vuejs.org/guide/mode-and-env.html#modes]]







