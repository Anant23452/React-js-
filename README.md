# React Learning Workspace

React notes and separate practice applications. The repository combines fundamentals, component exercises, and routing experiments.

## Start here

- [Learning notes](LEARNING_NOTES.md): the original detailed React/JavaScript notes, preserved in full.
- [Notes.md](Notes.md): additional notes.
- [React](React): a Vite/React practice application.
- [ReactRout/my-app](ReactRout/my-app): React Router and Axios practice.
- [Images](Images): diagrams referenced by the notes.

## Run an application

Use Node.js 24. Install dependencies inside the application you want to run:

~~~sh
git clone https://github.com/Anant23452/React-js-.git
cd React-js-/React
npm ci
npm run dev
~~~

For routing practice, use `ReactRout/my-app` instead. Each app has its own package and lock file. The repository root is not a single runnable React application.

The checked app manifests provide `dev`, `build`, `lint`, and `preview` scripts. Run these in the selected app directory.

## Scope

This repository records learning and experiments, including incomplete examples. The notes should be tested against the versions used by each app before being treated as a reference.

Next: add short project-specific READMEs to the apps, keep one focused example per topic, and add behavioral tests for state and navigation. Existing notes and their attribution are preserved in the linked notes file.
