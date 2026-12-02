# Test d'Autoescola Interactiu (Node.js + Express + SPA + BD)

Aplicació web de **test d'autoescola** desenvolupada amb **Node.js** i **Express** en 4 iteracions. Cada partida mostra **10 preguntes aleatòries** (1 pregunta, 1 imatge i 3 opcions de resposta) i registra el **temps total** en completar-les.

* **Desplegament:** `http://a25ramcarmor.daw.inspedralbes.cat:10100/`

## Configuració del projecte
* **Temàtica (T):** Test de preguntes d'autoescola (1 pregunta, 1 imatge i 3 respostes).
* **Funcionament (F2):** 10 preguntes escollides a l'atzar amb recompte del temps total trigat.
* **Format JSON (J):** Estructura base amb la pregunta, la imatge, les 3 opcions i `correctIndex`.

## Iteracions
1. **JSON i estàtics:** Lectura de les preguntes des del JSON amb Node/Express i servei d'imatges amb `express.static`.
2. **Sessió i partida:** Selecció de 10 preguntes aleatòries, separació entre consulta i validació, dades no manipulables a la sessió i resultat final (ex. `7/10`) amb el temps total.
3. **Base de dades i SPA:** Migració a BD mantenint el format de sortida, frontend SPA amb `fetch` i rutes `getPreguntes` (sense `correctIndex`) i `finalitza` (`{ totalRespostes, respostesCorrectes }`).
4. **CRUD i imatges:** Panell d'administració per llistar, crear i editar preguntes, respostes i `correctIndex`, amb pujada d'imatges via `<input type="file">` a la carpeta estàtica i *path* desat a la BD.

## Execució
```bash
npm install
npm start
