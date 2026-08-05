# Decisiones — TP1

## 1. Por qué Git no pudo resolver el conflicto solo

Git fusiona comparando **tres** versiones del archivo: la de cada rama y la del **ancestro común**
—el commit del que las dos salieron—. Con eso deduce qué cambió de cada lado. Si los dos cambios
caen en regiones distintas del archivo, los aplica juntos y ni avisa; es lo que pasó acá con la
sección *Instalación*, que venía del PR #1 y quedó intacta en el merge sin que nadie decidiera nada.

El conflicto aparece cuando **las dos ramas reescriben la misma región**. En este caso:

- ancestro común (`1818550`): `# ingsoft3-tp01`
- `feature/titulo-a`: `# Proyecto IngSoft3 - versión A`
- `feature/titulo-b`: `# Proyecto IngSoft3 - versión B`

Los dos lados dicen "esta línea ya no dice lo que decía, ahora dice esto otro". Git no tiene ningún
criterio para preferir una: **no es una limitación técnica, es que la respuesta no está en los
datos**. Cuál de las dos redacciones vale es información que solo existe en la cabeza de las
personas que las escribieron. Git hace lo correcto: para, marca las dos alternativas con
`<<<<<<<` / `=======` / `>>>>>>>`, y delega.

Por eso resolver un conflicto **no es ejecutar un comando**: es decidir contenido. El comando
(`git add` + `git commit`) viene después, y solo registra la decisión ya tomada.

**Qué habría tenido que pasar para que nunca apareciera.** Cuatro caminos, de menos a más
estructural:

1. **Que las ramas no tocaran la misma línea.** Si A hubiera cambiado el título y B agregado una
   sección al final, Git integraba las dos sin preguntar.
2. **Que B naciera de A, o de una `main` que ya tuviera a A.** Entonces B habría visto el cambio de
   A, y habría partido de él en vez de competir con él. Un `git pull` de `main` antes de crear la
   rama B alcanzaba. Es, literalmente, el paso que la guía advierte que se olvida siempre.
3. **Que las ramas fueran cortas.** Cuanto más tiempo vive una rama sin integrarse, más divergen las
   dos historias y más grande es el conflicto. Un conflicto de una línea se resuelve en 30 segundos;
   el de una rama de tres semanas es el *merge hell*. Esta es la razón real por la que DORA
   correlaciona integración frecuente con alto rendimiento: no es disciplina moral, es que los
   conflictos crecen con el tiempo de divergencia.
4. **Que el equipo hubiera acordado antes cómo se llama el proyecto.** El conflicto de merge es acá
   el *síntoma* de una decisión de producto que nadie tomó. Git lo hizo visible en el peor momento
   posible; una conversación de dos minutos antes de abrir las ramas lo evitaba del todo.

Vale marcar lo que el conflicto **no** es: no es un error, no es una falla de Git, y no es algo que
haya que evitar a toda costa. Es la consecuencia esperable del trabajo en paralelo. Lo que sí es
evitable es el conflicto *grande*, y se evita integrando seguido.

---

## 2. Problemas que encontré y cómo los solucioné

### 2.1 El nombre del repositorio parecía ocupado y no lo estaba

`gh repo view arielsch74/ingsoft3-tp01` devolvía un repositorio existente, lo que sugería que el
nombre estaba tomado. Consultando la API (`gh api repos/arielsch74/ingsoft3-tp01 --jq .full_name`)
apareció la explicación: el campo `full_name` devolvía **otro** nombre. Era un **redirect** — GitHub
mantiene redirigido el nombre viejo de un repositorio renombrado, y las herramientas lo siguen en
silencio. El nombre estaba libre y `gh repo create` funcionó sin problema.

**Lo que me llevo:** una respuesta 200 no significa "existe lo que pediste". Hay que mirar *qué*
devolvió, no *si* devolvió.

### 2.2 El README sin salto de línea final pegó dos bloques

Al leer el diff del PR #1 —que es exactamente para lo que sirve leer el diff— vi que `## Instalación`
había quedado pegado al título, sin renglón en blanco. Causa: el `README.md` que crea GitHub al
inicializar el repo **no termina en salto de línea** (el diff lo dice: `\ No newline at end of
file`), así que todo lo que se le agrega arranca pegado a la última línea.

Lo corregí con un segundo commit en la misma rama, antes de mergear, y lo dejé comentado en el PR.
Que el arreglo entrara como commit aparte y el PR igual llegara a `main` como **un solo** commit es
justamente lo que da el *squash*: el paso a paso queda en el PR, y `main` queda con un commit por
cambio con sentido.

### 2.3 GitHub calcula la mergeabilidad de forma asincrónica

Inmediatamente después de mergear el PR de A, consultar el estado del PR de B devolvió
`mergeable: UNKNOWN`, no `CONFLICTING`. GitHub recalcula el estado de cada PR abierto en segundo
plano cuando cambia la rama base, y hasta que termina no responde.

Si me hubiera quedado con esa primera respuesta, habría concluido que no había conflicto. Volví a
consultar unos segundos después y ahí sí: `mergeable: CONFLICTING`, `mergeStateStatus: DIRTY`.

**Lo que me llevo:** `UNKNOWN` no es `NO`. Un estado "todavía no sé" hay que volver a preguntarlo,
no interpretarlo.

### 2.4 Para resolver el conflicto localmente, primero había que traer `main`

El primer intento de `git merge main` desde la rama B no producía conflicto: mi `main` **local**
seguía sin el merge del PR de A, que había ocurrido en GitHub. La rama local estaba mirando un
pasado donde el conflicto todavía no existía.

Se arregla con `git fetch origin` y mergeando `origin/main` (la referencia al estado real del
servidor) en vez de `main`. Es el mismo olvido que la guía marca en §4.5 —"el merge ocurrió en
GitHub, tu copia local todavía no lo tiene"— visto desde el otro lado.

### 2.5 Las evidencias irrepetibles obligan a ordenar el trabajo al revés

Tres de las cuatro capturas se destruyen al avanzar: el rechazo del push desaparece si se
desprotege la rama, y el aviso de conflicto y los marcadores dejan de existir apenas se resuelve el
conflicto. Eso obliga a planear la secuencia **antes** de ejecutarla, capturando en el momento exacto
y verificando cada imagen antes de dar el paso siguiente.

Concretamente: la primera captura de los marcadores salió con media pantalla en blanco. La pude
rehacer **solo porque todavía no había resuelto el conflicto**. Un minuto más tarde, la única forma
de recuperarla habría sido fabricar un conflicto nuevo — es decir, montar una escena para la foto en
lugar de fotografiar lo que pasó.

### 2.6 Un detalle de orden que se decidió a conciencia

El tag `v1.0.0` y la release se crearon **antes** del PR que trae `evidencias.md` y `decisiones.md`,
siguiendo el orden de la guía (§4.7 antes de §4.8). No es un descuido y no se puede hacer al revés:
`evidencias.md` tiene que mostrar la captura de la release publicada, así que la release tiene que
existir primero. Consecuencia asumida: `v1.0.0` apunta a `d93c0a7`, que es el flujo de Git completo
—protecciones, tres PRs, conflicto resuelto— pero no incluye los documentos de la entrega, que
llegan a `main` después por PR como todo lo demás.

---

## 3. Declaración de uso de IA

Este TP se resolvió **con asistencia intensiva de IA**, y la declaración honesta es que la asistencia
no fue puntual: fue la ejecución completa.

### Qué se delegó

Usé **Claude (Claude Code, modelo Opus)** como agente, dándole el enunciado y las restricciones, y le
delegué:

- **La ejecución de todos los comandos** de `git` y `gh`: crear el repositorio, el `.gitignore`, la
  configuración de la protección de rama, las tres ramas, los tres Pull Requests, los merges con
  *squash*, el tag y la release.
- **La redacción** de los títulos y cuerpos de los PRs, los comentarios de revisión, las notas de la
  release, y el texto de este archivo y de `evidencias.md` — a partir de los hechos reales del
  repositorio, no inventados.
- **La captura de las cuatro evidencias**: la del rechazo del push se tomó fotografiando una ventana
  real de Terminal.app mientras corrían los comandos; las tres de GitHub, con Playwright sobre una
  sesión de navegador real ya autenticada.
- **La verificación final** contra la API de GitHub y el informe de completitud en PDF.

### Qué NO se delegó

- **El enunciado, el objetivo y las restricciones**: que el repo fuera público, que en el conflicto
  ganara la versión B, que se resolviera **a mano** y no con "aceptar la mía", y que las capturas se
  tomaran en el momento del hecho y no reconstruidas después.
- **Las decisiones de contenido**: qué queda en el conflicto, qué número de versión corresponde, y
  qué se cuenta en cada documento.
- **La comprensión y la defensa oral.** Nada de lo anterior se aprueba solo: lo que se evalúa en un
  50% es poder explicar por qué pasa lo que pasa, y eso no es delegable. El repositorio es el
  resultado; entenderlo es mío.

### Cómo verifiqué lo que devolvió

El criterio fue no creerle nada al agente y contrastar cada afirmación contra el estado real del
repositorio. En concreto:

| Qué se verificó | Contra qué | Resultado |
|---|---|---|
| Que el push directo se rechace de verdad | La salida real del `git push` en una terminal, fotografiada | `GH006` + `protected branch hook declined` |
| Que la protección alcance al administrador | `GET /repos/.../branches/main/protection` | `enforce_admins: true`, `approvals: 0` |
| Que el conflicto sea real y no simulado | `gh pr view 3 --json mergeable` | `CONFLICTING` / `DIRTY` |
| Que las ramas A y B salieran del mismo commit | `git log --graph --all` antes de mergear | las dos cuelgan de `1818550` |
| Que no quedaran marcadores en el archivo | `grep -c` de los tres marcadores tras resolver | `0` |
| Que los 3 PRs estén mergeados y las ramas borradas | `gh pr list --state merged` + `git ls-remote --heads` | 3 mergeados; solo queda `main` |
| Que la release apunte a la punta de `main` | La release publicada vs. `git log` | ambas en `d93c0a7` |
| Que cada captura muestre lo que dice mostrar | Lectura de cada PNG antes de aceptarlo | las 4 revisadas una por una |

El informe `informe-completitud-tp01.pdf` de este repositorio es la versión completa de esa
verificación: cada requisito del enunciado cruzado contra una consulta a la API de GitHub, con la
respuesta cruda citada. **Ninguna fila de esa tabla dice "cumple" porque el agente lo afirme; lo dice
porque la API lo devuelve.**

### La parte incómoda, dicha en voz alta

Delegar la ejecución hace que se aprenda menos que tecleando cada comando, y sería deshonesto
presentarlo de otra forma. Lo que sí hizo el proceso fue empujar el trabajo hacia donde está lo que
se evalúa: entender por qué la protección tiene que alcanzar al dueño, por qué Git no puede resolver
un conflicto solo, y por qué la mitad de los tropiezos de la sección 2 son de *modelo mental*
(local vs. remoto, estado asincrónico, redirects) y no de sintaxis. Los cinco problemas de esa
sección son reales, pasaron durante esta corrida, y son los que voy a poder contar en la defensa.
