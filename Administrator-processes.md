This page is for the owner/developer of the web app.

## You will need

* The following domain-specific information from your organisation's internal documentation:
   1. The web address (URL) of the APPS SCRIPT PROJECT
   2. The web address (URL) of the STABLE APP
   3. The web address (URL) of the DEV APP
   4. The web address (URL) of the MASTER SPREADSHEET
   5. The web address (URL) of the TEST SPREADSHEET (optional)
   6. The web address (URL) of the GCP PROJECT

## A. Set up the project hosting

Application files are stored in this *Github* repository and hosted in *Google Apps Script*.

### Create an Apps Script project

1. <https://script.google.com/> > *Start scripting* > Log in
2. <https://script.google.com/> > *New project* > *Untitled project* > type *Gsheet Search*
3. *Project Settings* (cog icon) > *Show "appsscript.json" manifest file in editor*
4. *Project Settings* (cog icon) > *Script ID* > *Copy* (this is the same ID as shown in the URL i.e. `https://script.google.com/home/projects/{ID}`)

## B. Configure development environment

#### Online development

Application code may be edited and deployed using the *Apps Script* project IDE (<https://script.google.com/> > *My Projects* > *Gsheet Search* > *Editor*), which is similar to VSCode.

#### Local development

Alternatively, application code can be cloned to your local development environment using [clasp](https://github.com/google/clasp). This simplifies some aspects of development and allows the code to be checked into version control (i.e. this repo).

This [Medium article about clasp](https://medium.com/geekculture/how-to-write-google-apps-script-code-locally-in-vs-code-and-deploy-it-with-clasp-9a4273e2d018) outlines the benefits of this approach.

To configure the CLASP configuration file:

1. Open `.clasp.json`
2. Locate the `scriptId` property and change its value to your script ID

Then:

```sh
npm install
npx clasp login
```

### Workflow

#### Sync

Get the latest code from the server, to capture changes from any developers not using the Github repo.

```sh
npx clasp pull
```

#### Develop

Code execution can be tested by directly calling the serverside functions contained in `Main.js`.

This is a great way to get developer-friendly error messages, rather than the user-friendly ones provided in-app.

Due to issue [#1](https://github.com/dotherightthing/gsheet-compost-collections-app/issues/1), this requires jumping over to the online development environment.

```sh
npm run editor
# 'Select function to run' from the dropdown:
# doGet - tests the template generation
# Click 'Run'
```

## C. Provide access to a collector

Collectors will email you to request access to the app and its accompanying spreadsheet.

You will need their `@gmail.com` email address.

### 1. Share the MASTER SPREADSHEET with any editors and app users

1. Open the MASTER SPREADSHEET
2. *Share > Add people and groups > [Enter email] > Editor*

Note:

* The app reads and writes organisational data, therefore users require permission to edit the spreadsheet in order to access the app.
* If the spreadsheet is not shared, the user may still be able to view it, but they will not see the drop-down menus or the *App Help* menu item, and the app will not be able to write to it.

### 2a. Spreadsheet users - share the APPS SCRIPT PROJECT, which is linked to the spreadsheet as a code library

1. Open the STABLE APP
2. *Share this project with others > Add people and groups > [Enter email] > Editor*.

Note:

* *Viewer* access only provides access to the STABLE (deployed) version of the app
* *Editor* also provides access to the *Deploy* menu and in turn the DEV (head) version of the app.

### 2b. App users - share the GCP PROJECT (during development)

GCP stands for Google Cloud Platform.

During development, the app has a status of *testing* rather than *in production*. While in testing, only test users may access the app.

Add a test user:

1. Open the script's parent GCP PROJECT
2. *OAuth user cap > Test users > + ADD USERS*
3. This user is now allowed to access the STABLE version. The DEV version will show a prompt to 'Request access'.
