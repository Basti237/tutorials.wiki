## Inhalt
* [Konfiguration](#konfiguration)
  * [Nutzername und E-Mail konfigurieren](#nutzername-und-e-mail-konfigurieren)
  * [Proxy definieren](#proxy-definieren)
  * [Shortcuts definieren](#shortcuts-definieren)
* [Arbeiten mit eigenem Branch](#arbeiten-mit-eigenem-branch)
  * [Branch auschecken](#branch-auschecken)
  * [Status des aktuellen Stands abfragen](#status-des-aktuellen-stands-abfragen)
  * [Alle Änderungen oder die einer einzelnen Datei verwerfen](#alle-%C3%84nderungen-oder-die-einer-einzelnen-datei-verwerfen)
  * [Änderungen stashen](#%C3%84nderungen-stashen)
  * [Commits auf Branch nur am Ende](#commits-auf-branch-nur-am-ende-merge-commits-nicht-zwischendrin)
  * [Commit erstellen](#commit-erstellen)
  * [Änderungen von remote abrufen und aktualisieren](#%C3%84nderungen-von-remote-abrufen-und-aktualisieren)
  * [Einzelne Commits "cherry-picken"](#einzelne-commits-aus-anderen-branches-in-den-aktuellen-branch-transportieren)
  * [Anderen Branch in den aktuellen mergen](#anderen-branch-in-den-aktuellen-mergen)
* [Anzeige des Branchnamens](#anzeige-des-branchnamens)
* [Autovervollständigung](#autovervollst%C3%A4ndigung)


## Konfiguration
### Nutzername und E-Mail konfigurieren
```bash
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```
### Proxy definieren
* in `.gitconfig`
```Ini
# HTTP Proxy
[http]
	proxy = <proxy_host>:<proxy_port>
# HTTPS Proxy
[https]
	proxy = <proxy_host>:<proxy_port>
```
### Shortcuts definieren
* in `.gitconfig`
```Ini
# Einleiten der Shortcuts
[alias]
# Shortcut ohne Textausgabe
	st    = status
# Shortcut mit Textausgabe
	ste   = !echo = git status && git status
```
* Definition von Farben (in .gitconfig)
```Ini
[color]
	ui = true
[color "diff"]
	#meta = yellow white
	frag = magenta bold
	#old = red bold
	#new = green bold
[color "status"]
	#added = yellow
	changed = red bold
	untracked = yellow
```

## Arbeiten mit eigenem Branch
### Branch auschecken
```bash
/* Listet die Branches auf (ohne r Option nur die lokalen, mit die remote). */
$ git branch [-r]
-- Checkt den angegebenen Branch auschecken. */
$ git checkout <branchname>
/* Merged den angegebenen Branch in den aktuellen. */
$ git merge [branch]
/* Historie des Branches anzeigen. */
$ git log
/* lokalen Branch löschen (mit -D statt -d wird das löschen erzwungen,
 * beispielsweise bei vorhandenen Commits, welche nicht gepusht wurden, notwendig). */
$ git branch -d <branchname>
/* Löscht den angegebenen remote Branch. */
$ git push origin --delete <branchname>
```
### Status des aktuellen Stands abfragen
```bash
/* Anzeige von gelöschten, hinzugefügten und geänderten Dateien. */
$ git status
/* Anzeige aller konkreten Änderungen. */
$ git diff
/* Anzeige der konkreten Änderungen einer Dateien. */
$ git diff <file>
```
### Alle Änderungen oder die einer einzelnen Datei verwerfen
```bash
$ git reset [file]
```
### Änderungen stashen
```bash
/* Stash mit Namen <name> erstellen. */
$ git stash save "<name>"
/* Alles Stashes auflisten. */
$ git stash list
/* Bestimmten Stash (n = Index) anwenden. */
$ git stash apply stash@{n}
/* oder mit RegEx Stash mit bestimmten Namen. */
$ git stash apply stash^{/name}
/* Stash an Index n löschen. */
$ git stash drop stash@{n}
/* Alle Stashes löschen. */
$ git stash clear
```
### Commits auf Branch nur am Ende (Merge-Commits nicht zwischendrin)
```bash
/* Uncommitede Änderungen stashen. */
$ git stash
/* Aktuellen Stand abholen. */
$ git fetch
/* rebase auf Head des Haupzweiges. */
$ git rebase origin/development
/* Bei Merge-Fehlern, diese lösen und hinzufügen. */
$ git add <file>
/* Rebase weiterführen. */
$ git rebase --continue
/* Uncommittete Änderungen aus Stash holen. */
$ git stash pop
/* git push mit force, um Branchhistorie neu zu schreiben. */
$ git push --force
```
### Commit erstellen
```bash
/* Hizufügen zu Commit (* fügt alle Änderungen hinzu). */
$ git add [file]
/* Entfernt hinzugefügte datei wieder. */
$ git remove [file]
/* Commit erstellen. */
$ git commit -m "[Beschreibung]"
```
### Änderungen von remote abrufen und aktualisieren
```bash
/* Änderungen abrufen. */
$ git pull
/* Lokale Änderungen an Remote senden. */
$ git push
```
### Einzelne Commits aus anderen Branches in den aktuellen Branch "transportieren"
```bash
/* Commit in den aktuellen mergen */
$ git cherry-pick <commit-hash>
/* Cherry-Pick nach Konflikt weiterführen */
$ git cherry-pick --continue
/* Cherry-Pick nach Konflikt abbrechen */
$ git cherry-pick --abort
```
### Anderen Branch in den aktuellen mergen
```bash
/* Branch in den aktuellen mergen */
$ git merge <branchname>
/* Merge abbrechen */
$ git merge --abort
```
### Einzelne Datei zurücksetzen
```bash
git checkout HEAD -- my-file.txt
```

### Änderungen in Patch erfassen und Patch anwenden
```bash
/* Erstellen */
git diff > changes.patch
/* Anwenden */
git apply changes.patch
```

## Anzeige des Branchnamens
* Anzeige des Branchnamen in Konsole neben Verzeichnis
 * [.git-prompt.sh](https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh) laden (darauf achten als `.git-prompt.sh` speichern)
 * Datei anschließend neben die `.bashrc` legen
 * In der `.bashrc` die folgenden Zeilen ergänzen
   ```Ini
   source ~/.git-prompt.sh
   export PS1='\[\e]0;\w\a\]\n\[\e[32m\]\u@\h \[\e[33m\]\w\[\e[0m\]$(__git_ps1 " (%s)")\n\$ '
   export GIT_PS1_SHOWDIRTYSTATE=true
   ```

## Autovervollständigung
* Autovervollständigung für git
 * [.git-completion.bash](https://github.com/git/git/blob/master/contrib/completion/git-completion.bash) laden (darauf achten als `.git-completion.bash` speichern)
 * Datei anschließend neben die `.bashrc` legen
 * In der `.bashrc` die folgenden Zeilen ergänzen
   ```Ini
   source ~/.git-completion.bash
   ```