# CONTRIBUTING

## Getting started

- [ ] Installer claat, l'outil de génération de fichiers codelabs de Google :
  - soit en téléchargeant le binaire correspondant à votre OS sur la [page des releases](https://github.com/googlecodelabs/tools/releases/latest) (c'est ce que fait la CI),
  - soit, si vous avez [Go](https://go.dev/dl/), avec `$> go install github.com/googlecodelabs/tools/claat@latest`

Des instructions détaillées sont disponibles ici: <https://github.com/googlecodelabs/tools/blob/master/sample/codelab.md>

## Génération des TPs au format Codelabs

Il n'est pas pérenne de modifier les fichiers HTML directement, ils seront écrasés à chaque génération de TP codelabs.

Il est préférable de les générer comme suit:

```bash
cd TP_instructions;
claat export tp*.md;
```

ou de manière équivalente avec le makefile: `$> make instructions` pour générer les instructions de TP.

La commande `claat export` générera un dossier pour chaque fichier markdown contenant ses sources statiques au format HTML+CSS+JS.

Il est ensuite possible d'ouvrir le fichier `tp1/index.html` dans un navigateur pour consulter le rendu des instructions de TP au format codelabs.

## Créer un nouveau TP

- [ ] Dupliquer le fichier `tp1.md`, nommer la copie comme souhaité (ex: `tp14.md`)
- [ ] Editer le fichier `tp14.md` avec le contenu voulu
  - [ ] Si des pièces sont à joindre (comme des images), les placer dans `docs/tp14/`,
- [ ] Générer le TP au format codelabs avec `$> claat export tp14.md` ou `$> make instructions`.

## Schémas mermaid

claat n'affiche pas les blocs `mermaid` : ils apparaissent comme du texte brut dans les pages générées. Les schémas sont donc insérés comme images PNG, avec leur source `.mmd` à côté dans `docs/tpN/`.

Pour régénérer une image après avoir modifié sa source :

```bash
cd TP_instructions/docs/tp6;
npx -y @mermaid-js/mermaid-cli -i schema_worker_uvicorn.mmd -o schema_worker_uvicorn.png -s 3 -b white;
```
