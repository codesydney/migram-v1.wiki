This page is intended for <IMS ProjectName> contributors including development instructions, folder structures, branching name standards..

## Table of contents
- [Recommended IDE settings](#recommended-ide-settings)
  - [vscode](#vscode)
- [Folder structure](#folder-structure)
  - [frontend (react)](#frontend-react)
  - [backend (express)](#backend-express)
- [Branching standards](#branching-standards)
  - [Step By step](#step-by-step)
- [run scripts](#run-scripts)

---

## Recommended IDE settings

### vscode

Installed `prettier` globally on your system

```shell
npm install -g prettier
```

Install the `prettier` extension on vscode

config vscode to format your file using `prettier` on every save by adding this into your vscode `settings.json`

```json
    "editor.formatOnSave": true,
    "[javascriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    }
```

> This will affect every js/jsx file you'll work on using vscode.
> Simply remove these if you want to revert the settings.
>
> Look up on adding this to `.vscode` instead to limit this setting for this workspace

---

## Folder structure

The repo contains different folders for both the front-end(client) and back-end(server)

### frontend (react)

Dependencies

| Package          | Description                   |
|:-----------------|:------------------------------|
| react            | base react module             |
| axios            | handle api calls              |
| react-router-dom | handle routing in react       |
| material-ui      | component library for styling |

In general, try to:
- use functional components, react hooks
- split complex components into 2 separate:
  - wrapper components `NameWrapper.jsx` handling containing logic (api calls) then pass data into the pure component
  - styled components `Name.jsx` handling the look of it on the front end.
> not strict, feel free to use react class components and keep them combined if its clearer for you that way

`src` folder structure
```
src/
|_ app/             app components/wrapper components, set overall style, handle routing
|_ assets/          non-code assets (images)
|_ components/      common components
|_ context/         react context
|_ utils/          utility helper functions
|_ pages/           main wrapper/style components for each pages
|_ index.html       entry point, apply global context, global themes
|_ // any other global configs styling stuff
```

### backend (Express.js/Node.js)

Express API server

folder structure

```
|_ configs/         store configs, util functions, middleware
|  |_ logging.js    custom logging functions
|  |_ config.js     server configs
|_ models/          data model
|_ routes/          setup api routes with controllers
|_ controllers/     controllers definitions
|_ .env             environment variables
|_ server.js        main server entry point, configs, api routing
``` 

---

## Branching standards

> not set, feel free to propose another strategy

The branching strategy,

- `main` the production branch, where everything is tested to be functional.
- `dev` development branch mainly to handle merging, conflicts and final testing before moving into `main`
- `feature branches` where you will implement your features as according to the backlog.

### Step By step

after cloning the repo
1. switch to `dev` branch with `git checkout dev`
2. create and switch to your feature branch according to the kanban board or your name
   - `git checkout -b xx_yy_feature_name`
  For example 
  ```sh
  ➜  web git:(main) ✗ git checkout dev                
  Switched to branch 'dev'
  ➜  web git:(dev) ✗ git checkout 02_01_landingPage 
  Switched to branch '02_01_landingPage'
  ➜  web git:(02_01_landingPage) ✗ 
  ```

3. then you can start developing ( refer to [run scripts](#run-scripts) to get started)

---

## run scripts

install/reinstall node packages
```sh
# will install packages for both web and server
npm install
# or
npm i
```

for development 
```sh
# while in the main folder
npm run dev-web
npm run dev-server

# while in web or server
npm start
```

for prod?
```sh
npm build
npm run serve
```