<p align="center"> 
  <img src="https://heroku-blog-files.s3.amazonaws.com/posts/1488416188-yarn-logo.png" width="25%">
</p>

# Notizen zu Yarn

Ist ein Dependency-Management Tool als Alternative zu [```npm```](https://www.npmjs.com/). Dieser ist allerdings schneller, betet einen offline Modus und nutzt das selbe Repository wie ```npm```. Somit sind sämtliche Artefakte auch über yarn nutzbar. Installationsdetails sind auf der Homepage von [```yarn```](https://yarnpkg.com/en/) zu finden.

## Neues Projekt aufsetzen
```bash
$ yarn init
```
## Dependencies zum Projekt hinzufügen
```bash
$ yarn add <PackageName>

/* oder wie folgt, um die Dependency den devDependencies, peerDependencies oder optionalDependencies zuzuordnen. */
$ yarn add <PackageName> (--dev|--peer|--optional)
```

## Version einer Dependency aktualisieren
```bash
$ yarn upgrade <PackageName>
```

## Dependency wieder löschen
```bash
$ yarn remove <PackageName>
```

## Alle Dependencies eines Projektes installieren 
```bash
$ yarn

/* Oder. */
$ yarn install
```

## Durch yarn verwalteter Cache 
```bash
/* Ausgabe des Ordners für Cache. */
$ yarn cache dir

/* Cache-Ordner ändern. */
$ yarn config set cache-folder <Pfad>

/* Auflisten aller gecachten Dependencies. */
$ yarn cache list [--pattern]

/* Cache löschen (nur bestimmte Dependency). */
$ yarn cache clean <PackageName>
```

https://yarnpkg.com/en/docs/cli