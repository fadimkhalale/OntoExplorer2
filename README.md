# OntoExplorer 2

## Setup

1. Install [Node 20](https://nodejs.org/en/download/)
2. run `corepack enable`
3. run `pnpm install`
4. run `pnpm run dev` to start the development server. Server should be available at `http://localhost:3000`

## Develop a Widget

1. Locate your widget in `components/widget/` and start editing it. If you need to create a new widget, create a new file in the same directory.
2. Create new components if needed.
3. File changes will be hot reloaded. 

## Workflow

1. Create a new branch for your feature
2. Open a Merge Request to `develop` branch. (as draft)
3. Commit and push changes to your branch
4. Once you are done, set the MR as ready for review

## Recommendations

- Try to keep your components as simple as possible:
  - a component should have a single responsibility
  - a component should be reusable
  - a component must not be aware of the context it is used in
- Start by simply displaying the data, then add interactivity, then add styling
- SparQL queries and data fetching should not be necessary for the first steps of development
- use Composition API for Vue 3 components

## Local Fuseki für soft-delete issue #4 delete-funktion
Wenn Fehler ```cp: cannot create regular file '/fuseki/shiro.ini': Permission denied``` auftritt:
  - Den Owner auf den Docker-User setzen: ```$ sudo chown -R 100:101 <docker-volume-für-fuseki>/```
  ODER
  - Permissions für group und other auf rwx setzen: ```$ sudo chmod -R 777 <docker-volume-für-fuseki>/```

docker-compose.yml für fuseki
```
services:

  fuseki-store:
    container_name: fuseki-store
    image: "stain/jena-fuseki:4.8.0"
    restart: unless-stopped
    ports:
      - 9030:3030
    environment:
      - ADMIN_PASSWORD=iph6AsaePaer
      - JVM_ARGS=-Xmx2g -DentityExpansionLimit=0
    volumes:
      - ./fuseki-data:/fuseki
```

