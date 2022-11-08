This page is for the owner/developer of the web app.

## You will need

* Your organisation's [domain-specific settings](https://github.com/dotherightthing/gsheet-compost-collections-app/wiki/Domain-specific-settings)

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