# Main Branch
Es existieren zwei Main Branches, der **master** und der **develop** Branch. Diese beiden Branches existieren solange das Produkt existiert und weiterentwickelt wird.

![Git Branch model](http://nvie.com/img/git-model@2x.png)

## master
Enthält immer den Produktiven Code welcher komplett getestet ist und ausgerollt werden kann.

## develop
Enthält die aktuelle Entwicklung. Diese muss ebenfalls lauffähig sein und wird mittles Continuous Integration getestet.

![Git develop and master branch](http://i.stack.imgur.com/IVsnW.png)

# Support Branches

Zu den beiden Main Branches gibt es noch drei weitere Branche Typen.
Die **feature**, **release** und **fix** Branches werden nach Bedarf erzeugt und werden nur solange behalten wie Sie benötigt werden. Die **release** Branches werden primär für die Entwicklung an mehreren Versionen verwendet. Da in unserem Projekt dies nicht der Fall sein wird, werden wir diesen Typ auch nicht verwenden.

## feature
Enthält die Codeänderungen zu einem spezifischen Feature welches implementiert werden soll. In den Feature Branches wird nach dem Continuous Integration Prinzip programmiert und der Code nach jedem Commit getestet.

* Branch from:	develop
* merge into:	develop
* naming:	feature/&lt;*UC-Nummer*&gt;


## fix
Wird verwendet um kleine ungeplante Anpassungen vorzunehmen welche Fehler in der «master» Version verbessern. Hotfix Branches werden anschliessend in den «master» und in den «develop» Branche gemerged.

* Branch from:	master
* merge into:	develop und master
* naming:	fix/&lt;*Issue-nummer*&gt;

# Workflow 

##Branches erstellen
Wenn man ein neuse Feature entwickeln möchte, checkt man die aktuelle Version des **develop** Branch aus.

```
$ git checkout -b myfeature develop
Switched to a new branch "myfeature"
```

## Fertiges Feature in **develop** Branch mergen
Ein fertiges Feature wird entweder mittels *Pull request* oder der Konsole in den **develop** Branch gemerged.

```
$ git checkout develop
Switched to branch 'develop'
``` 

Dies wechselt zum Branch **develop**

```
$ git merge --no-ff myfeature
Updating ea1b82a..05e9557
(Summary of changes)
```

Dies merged den Branch **myfeature** in den aktuellen Branch

```
$ git branch -d myfeature
Deleted branch myfeature (was 05e9557).
$ git push origin develop
```

Dies löscht und pusht die Änderungen am Branch in das **origin** Repository (damit ist das Remote-Repository gemeint und nicht ein anderes Repository System)

Das `-no-ff` steht für *no fast-forward* und erstellt in jedem Fall ein neues Commit Objekt. Dies verhindert, dass man Informationen über die existenz des Feature-Branch verliert, und gruppiert alle Commits des neuen Features.

### Git und Visual Studio
Die Git Integration von Visual Studio beinhaltet leider nur einen Bruchteil der Features von Git. Unter anderem fehlt auch das *no Fast-Foward*. Möchte man nicht mit der Git-Shell arbeiten, hat [Source Tree](https://www.sourcetreeapp.com/) von Atlassian eine fast vollständiges Git UI zur verfügung. 