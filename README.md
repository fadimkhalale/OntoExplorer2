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

## `Issue #4` auf Branch `4-muelleimer-widget` - Proof of Concept (Nold, Stähling, Staschenuk)

### Setup
1. `docker compose up` mit diesem docker file (das file liegt auch [hier](https://gitlab.dit.htwk-leipzig.de/semantic-web/stehling-nold-staschenuk/attribute-loeschen/)):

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
    user: root
    volumes:
      - ./fuseki-data:/fuseki
```
  - Wenn Fehler `cp: cannot create regular file '/fuseki/shiro.ini': Permission denied` auftritt:
    - Den Owner auf den Docker-User setzen: `$ sudo chown -R 100:101 <docker-volume-für-fuseki>/`
    ODER
    - Permissions für group und other auf rwx setzen: ```$ sudo chmod -R 777 <docker-volume-für-fuseki>/```
  - Danach nochmals `docker compose up` - Sollte aber eigentlich durch user: root behoben sein.

2. Wenn fuseki-store mit der Nachricht `Fuseki is available :-)` läuft, localhost:9030 besuchen und ein neues Dataset mit dem Namen `DeletedData` UND der Option `Persistent (TDB2) – dataset will persist across Fuseki restarts` erstellen. Das Dataset MUSS genau diesen namen haben, sonst wird es nciht funktionieren. Wir haben es irgendwie nicht geschafft, es funktionierend ins config.ttl zu schreiben - daher manuelle Einrichtrung.
3.  Erst wenn all diese Schritte abgeschlossen sind, kann ontoexplorer wie oben per `pnpm run dev` gestartet werden

### Funktionstest
1. Nun sollten auf der Pane für Ressourcen 10 PDF-Tripel erscheinen.
2. Mit einem Klick auf `Delete` wird das entsprechende Tripel gelöscht und die Liste neu geladen.
3. Um zu verifizieren, dass die Löschung auch wirklich erfolgreich über fuseki-store lief: 
  - Credentials: (admin:iph6AsaePaer) wie im docker-compose.yml
  - http://localhost:9030/#/dataset/DeletedData/edit aufrufen > list current graphs > default
  - Hier sollten nun alle gelöschten Tripel abgelegt sein
4. Um die Löschung Rückgängig zu machen, können auch unter:
  - http://localhost:9030/#/dataset/DeletedData/edit aufrufen > list current graphs > default
  - Sämtliche einträge gelöscht werden, danach auf `save` klicken und den ontoexplorer neu laden (F5 für soft reload, ctrl+r für strong reload)
  - Nach dem Neuladen, sind alle 10 Tripel wieder im Ontoexplorer zu sehen und können genauso wieder gelöscht werden.

### Erklärung
#### Files:
- `/ontoexplorer2/data/dummy.json` Eine Liste an 10 echten RDF-Tripeln, die wir hardgecoded haben, um den PoC zeigen zu können, diese Funktionalität wird durch eine andere Gruppe bereitgestellt.
- `/ontoexplorer2/components/triple-delete-button.vue` Hauptkomponente für den Delete-Knopf, dieser schreibt das zu löschende Tripel in die fuseki-store, unsere lokale RDF-DB für das Soft-Delete. Hir ist auch eine Funktionialität, die ein neues Dataset anlegen kann, wenn DeletedData noch nciht existiert.
- `/ontoexplorer2/components/list-exp.vue` Experimentelle Liste, welcher final durch eine andere Gruppe geschrieben wird. Die Filterfunktionalität sollte allerdings übernommen werden.
- `/ontoexplorer2/components/widget/widget-ressources.vue` Hier wird die parent-Komponente von TripleDeleteButton eingbunden, nämlich ListExp

#### Ablauf Soft-Delete:
- Beim Laden vom Ontoexplorer2 wird die Fuseki-RDF-DB und das Dataset `DeletedData` von ListExp gesucht, daher ist es wichtig, dass diese vorher richtig läuft und das Dataset erstellt ist.
- Beim Laden werden zunächst alle 10 Tripel aus dummy.json geladen
![Screenshot_20240915_114531](/uploads/ca460d70463f1858265cb871590d532f/Screenshot_20240915_114531.png)
- Beim Laden läuft ein Fetch http://localhost:9030/DeletedData/query ab, welcher ALLE Tripel aus dem Dataset holt. Als nächstes läuft ein Filter ab, welche alle gefetchen Tripel mit denen aus dummy.json abgleicht.
- Nur die Tripel, die NICHT in DeletedData lagen, werden darauf angezeigt
- Wenn auf Delete gedrückt wird, wird ein POST-Request an DeletedData in TripleDeleteButton geschickt und schreibt das entsprechende Tripel in die lokale Fuseki-RDF-DB
![Screenshot_20240915_114947](/uploads/63b7a0eeaeb1fd86d73c2eadd3a24a71/Screenshot_20240915_114947.png)
- Darauf wird die Liste refreshed, indem wieder neu gefetched, gefiltert und angezeigt wird. Hier wurde das Label "Herbsleben" gelöscht
![Screenshot_20240915_114955](/uploads/64536776ae2831980d4218f063d87beb/Screenshot_20240915_114955.png)
- Der Prefix ist aktuell noch <http://example.org/> und sollte geändert werden.