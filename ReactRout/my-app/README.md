# React Router and Axios Practice

A Vite/React exercise combining navigation/routing helpers with Axios product requests and a rendered product list.

## Run locally

Use Node.js 24. From a clone of this repository:

~~~sh
cd ReactRout/my-app
npm ci
npm run dev
~~~

Open the URL printed by Vite. Run these commands inside this app directory:

~~~sh
npm run lint
npm run build
npm run preview
~~~

## Source and scope

Start at [src/App.jsx](src/App.jsx) and [package.json](package.json). This is API/routing practice. It does not implement an authenticated store or real checkout; request behavior depends on the configured demo endpoint.

The current package does not include an automated test script. Add behavioral tests around the main user interaction before treating the exercise as complete. The application was bootstrapped with Vite/React; retain library and source-design credits when extending it.
