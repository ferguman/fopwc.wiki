# Install Node.js and Vue

Follow the instructions here: [Installation Vue CLI 3](https://cli.vuejs.org/guide/installation.html)

# Clone fopvue Repo

```git clone https://github.com/ferguman/fopvue```

# Create your local Vue project

```vue create -p ferguman/fopvue -b fopvue``` Select the overwrite option.

```cd fopvue```

```npm run serve``` - Check that you can run the development server. Goto http://localhost:8080 to confirm the app is running is ok.

Install Vuetify

```vue add vuetify``` - Choose the Default option.

```git add .```

```git commit -m 'initial setup'```

```npm run serve``` - Check that you can still run the development server successfully. Goto http://localhost:8080 to confirm that the app is running ok. Note that Vuetify replaces the existing home screen with it's own.

Now setup git to be in sync with the fopvue github repo

```git remote add origin https://github.com/ferguman/fopvue```

```git fetch --all```

```git reset --hard origin/master``` - This is the command that overwrites files on your computer with the versions from the repo.  Thus this is where trouble can start with mismatches in versions or missing/new stuff (e.g. components, plugins).  If you can no longer run ```npm run serve``` after this command is run than run ```git log --oneline --decorate``` to get an idea of what changed.  Send this info to the project maintainers.

```git log --oneline --decorate```

```git checkout master```

```git status``` You should see a message indicating that their is nothing to add or commit. In other words you have a new Vue project that is in sync with the master branch of fopvue

```npm run serve``` Confirm that you can still serve fopvue successfully on your local machine.






