# Monitor Macro España

Dashboard estático para GitHub Pages. Incluye Pizarra de series, euríbor diario y conexiones directas al BCE, Comisión Europea, OCDE, INE y Banco de España. También mantiene series publicadas por BDSICE, incluidos los indicadores sintéticos del propio Ministerio de Economía.

La actualización se ejecuta mediante `.github/workflows/update-data.yml`. Las instrucciones sobre las fuentes, la validación y las series pendientes están en [README_FUENTES_ORIGINALES.md](README_FUENTES_ORIGINALES.md). La información del euríbor está en [README_EURIBOR.md](README_EURIBOR.md).

Antes de subir este paquete, compara su contenido con la rama actual de GitHub para conservar los cambios posteriores. Las descargas automáticas deben verificarse ejecutando el workflow en GitHub.

## Historial reescrito el 2 de diciembre de 2026

El historial de `main` se reescribió el 2 de diciembre de 2026 (desde el commit del 20 de noviembre en adelante). El contenido de los ficheros no cambió, solo los identificadores de los commits. Un clon hecho antes de esa fecha no puede usar `git pull` directamente: Git dirá que las ramas han divergido.

Para poner al día un clon antiguo, ejecuta en su carpeta:

```sh
git stash --include-untracked   # guarda cambios sin commit, si los hay
git branch copia-antigua         # guarda commits locales que no se subieron
git fetch origin
git reset --hard origin/main
git stash pop                    # recupera los cambios sin commit
```

Si `copia-antigua` tenía commits propios que no estaban en GitHub, pásalos con `git cherry-pick <hash>`. Cuando todo esté bien, borra la copia con `git branch -D copia-antigua`. Un clon nuevo, hecho después de esa fecha, no necesita nada de esto.

## Pruebas del dashboard

GitHub Actions ejecuta las pruebas en cada pull request y cada push a `main`. Las pruebas de navegador usan los datos del repositorio y comprueban la navegación, el idioma, las modalidades de Blackboard, el ajuste estacional y las descargas CSV.

```sh
node --test
python -m pip install playwright==1.65.2
python -m playwright install chromium --only-shell
python -B -m unittest discover -s tests -v
```
