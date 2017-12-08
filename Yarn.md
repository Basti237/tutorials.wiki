<p align="center"> 
  <img src="https://ih0.redbubble.net/image.270043317.1488/flat,800x800,070,f.jpg" width="25%">
</p>

Ist ein Dependency-Management Tool als Alternative zu [```npm```](https://www.npmjs.com/). Dieser ist allerdings schneller, betet einen offline Modus und nutzt das selbe Repository wie ```npm```. Somit sind sämtliche Artefakte auch über yarn nutzbar. Installationsdetails sind auf der Homepage von [```yarn```](https://yarnpkg.com/en/) zu finden.

## Inhalt
* [Neues Projekt aufsetzen](#neues-projekt-aufsetzen)
* [Dependencies zum Projekt hinzufügen](#dependencies-zum-projekt-hinzuf%C3%BCgen)
* [Version einer Dependency aktualisieren](#version-einer-dependency-aktualisieren)
* [Dependency wieder löschen](#dependency-wieder-l%C3%B6schen)
* [Alle Dependencies eines Projektes installieren](#alle-dependencies-eines-projektes-installieren)
* [Durch yarn verwalteter Cache](#durch-yarn-verwalteter-cache)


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