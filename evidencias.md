# Evidencias — TP1

Las cuatro capturas marcadas 📸 en la guía, cada una tomada **en el momento en que ocurrió el
hecho**. Tres de ellas son irrepetibles: el rechazo del push desaparece si se desprotege la rama,
y tanto el aviso de conflicto como los marcadores dejan de existir en cuanto el conflicto se
resuelve.

---

## 1. Push directo a `main` rechazado

![push directo rechazado](img/01-push-rechazado.png)

Ventana real de terminal. Con `main` ya protegida, se hizo un commit local y se intentó `git push`.
GitHub lo rechaza del lado del servidor: `GH006: Protected branch update failed for refs/heads/main`
→ `Changes must be made through a pull request` → `! [remote rejected] main -> main (protected
branch hook declined)`.

Lo importante es **quién** fue rechazado: el dueño del repositorio. La protección se creó con *Do
not allow bypassing the above settings* (`enforce_admins: true`), así que alcanza también al
administrador. Una protección que el dueño puede saltear no protege nada.

Después de la captura, el commit local se descartó con `git reset --hard HEAD~1`.

---

## 2. El PR de la rama B no se puede mergear: conflicto

![aviso de conflicto en el PR](img/02-conflicto-en-pr.png)

Pull Request [#3](https://github.com/arielsch74/ingsoft3-tp01/pull/3) (`feature/titulo-b` → `main`),
justo después de haber mergeado el PR [#2](https://github.com/arielsch74/ingsoft3-tp01/pull/2)
(`feature/titulo-a`). GitHub muestra el badge rojo **Merge conflicts** arriba, el cartel *This
branch has conflicts that must be resolved* abajo con `README.md` como único archivo afectado, y el
botón **Squash and merge** deshabilitado.

Las dos ramas habían nacido del mismo commit de `main` (`1818550`) y reescribieron la misma línea.
Mientras A no estaba mergeada, el PR de B se veía perfectamente mergeable: el conflicto no nace
cuando se escriben los cambios, nace cuando se los intenta integrar.

---

## 3. Los marcadores del conflicto

![marcadores del conflicto](img/03-marcadores-conflicto.png)

Editor de conflictos de GitHub (`/pull/3/conflicts`) antes de tocar nada. Se ven las tres fronteras
que Git deja en el archivo cuando no puede decidir:

```
<<<<<<< feature/titulo-b   (Current change)
# Proyecto IngSoft3 - versión B
=======
# Proyecto IngSoft3 - versión A
>>>>>>> main               (Incoming change)
```

Arriba de `=======` está la versión de la rama actual, abajo la que ya está en `main`. El resto del
archivo (la sección Instalación, que venía del PR #1) **no** está en conflicto: Git fusionó solo esa
parte sin preguntar, porque ninguna de las dos ramas la tocó. El conflicto es quirúrgico, no del
archivo entero.

Arriba a la derecha se lee `1 conflict` y el botón **Mark as resolved** deshabilitado: GitHub no
deja marcar el archivo como resuelto mientras quede algún marcador.

Esta captura es la más frágil de las cuatro: el paso siguiente es justamente borrar esos marcadores.

---

## 4. La release `v1.0.0` publicada

![release v1.0.0 publicada](img/04-release-publicada.png)

Release `v1.0.0` con el badge **Latest**, apuntando al tag `v1.0.0` y al commit `d93c0a7` — que es
la punta de `main` después de mergear los tres PRs. Las notas dicen qué incluye la versión, escritas
para que las lea una persona, e incluyen la justificación de por qué `1.0.0` y no `0.x` según SemVer.

El tag se creó anotado desde la máquina (`git tag -a v1.0.0 -m "Primera versión estable del TP"` +
`git push origin v1.0.0`) y la release se publicó sobre ese tag ya existente. El check verde al lado
del hash indica que el commit está verificado.
