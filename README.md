# Memòria en arbre i memòria real utilitzada

**Concepció, disseny del mètode i direcció del projecte:** Daniel Callís Morales.
**Codi i documentació elaborats amb assistència d’IA:** Codex i Claude-Code.

![Memòria en arbre: documentació en arbre + context viu sota demanda](memoria-en-arbre-README.gif)

- [**Versió en tokens: documentació**](https://github.com/dcallism/memoria-en-arbre-i-memoria-real-utilitzada-public).
- [**Versió en caràcters: documentació i kit local**](https://github.com/dcallism/chatgpt-memoria-en-arbre-i-memoria-real-utilitzada-public).

La reconnexió d'un xat requereix indicar-li l'índex, disposar d'accés als documents i autoritzar-ne la consulta. La il·lustració no acredita càrrega automàtica ni recuperació de tot l'historial.

El GIF es comparteix sota [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), amb reconeixement de Daniel Callís Morales i indicació de l'assistència d'IA.

Especificació del sistema d'ús i gestió de la memòria d'un agent. Qualsevol agent amb accés a aquest repositori (p. ex. Codex) pot implementar-lo replicant l'estructura i les regles que es descriuen aquí.

> Versió documental de referència: llindars de 350.000 i 300.000 tokens.

---

## 1. Definicions

- **Memòria en arbre** — la memòria **documental** de l'agent, persistent, guardada en fitxers (p. ex. `.md`). És l'arbre de documents on viu el coneixement durador: normes, estat de projectes, lliçons, referències.
- **Memòria real utilitzada** — el **context viu** carregat en cada moment de treball (els tokens que l'agent té realment presents mentre resol una tasca). És limitada i s'ha de gestionar.

La idea central: la memòria en arbre pot ser molt gran, però en cada moment només se'n carrega a la memòria real **la branca que la tasca necessita**.

---

## 2. Estructura de la memòria en arbre (tres nivells)

La subdivisió és **recursiva i sense límit de nivells**: qualsevol subdocument que superi el llindar de mida es torna a dividir en informació transversal, un índex i nous subdocuments. Els tres nivells següents descriuen l'esquema inicial.

**Nivell 1 — Índex principal** (es carrega sempre; p. ex. `MEMORY.md`). Conté dues parts:
1. **Normes transversals**: les regles que apliquen a QUALSEVOL tasca (idioma, autoritat, permisos, format de comunicació, etc.). Cadascuna en una línia, amb un enllaç al seu fitxer de detall.
2. **Índex temàtic**: una línia per tema, cadascuna apuntant a un document-**concentrador** (`tema-*.md`).

L'índex principal ha de ser **prim**: normes + índex, res de detall.

**Nivell 2 — Concentradors temàtics** (`tema-*.md`). Un per tema. Cadascun té:
- Un **disparador** a la seva descripció ("consulta'm quan la tasca afecti aquest tema…") perquè el sistema el recuperi sol quan la tasca toca el tema.
- Les **normes pròpies del tema** (resum).
- Els **enllaços** als fitxers de detall granulars, amb un ganxo curt per cadascun.

**Nivell 3 — Fitxers de detall** (granulars). Un fet/document per fitxer. És on viu el detall; només s'obre sota demanda des del concentrador del seu tema.

Esquema:

```
Índex principal (sempre carregat)
├─ Normes transversals  → [fitxers de norma]
└─ Índex temàtic
   ├─ tema-A  → [detall A1, A2, …]
   ├─ tema-B  → [detall B1, B2, …]
   └─ tema-C  → [detall C1, …]
```

---

## 3. Regles de manteniment (llindars)

Dos llindars, complementaris:

### 3.1 Llindar de mida en disc: 300k tokens per document
Si **qualsevol document** de la memòria en arbre supera els **300k tokens**, s'ha de **subdividir** seguint la mateixa idea que l'índex principal:
1. una **capçalera amb la informació transversal** del document (el que aplica a tot el seu contingut), i
2. un **índex del document per temàtiques i matèries** que apunti a **sub-documents** nous, cadascun amb el seu detall.

Si l'**índex principal** supera els 300k, es **revisa la informació transversal i s'amplia l'índex** (més concentradors, o moure-hi blocs) perquè l'índex en descarregui el pes propi.

La subdivisió és **sense pèrdua**: el contingut es mou als sub-documents i s'enllaça des de l'índex; no s'esborra cap fet. (Es recomana verificar que la reconstrucció dels sub-documents és idèntica a l'original, i conservar un backup.)

### 3.2 Llindar de memòria real en ús: 350k tokens
Quan la **memòria real utilitzada** supera els **350k tokens**, s'ha de **revisar què es necessita realment pel moment de treball** actual i **rebaixar-la**:
- **traient de la memòria real les branques de l'índex** que ara no calen per a aquesta feina;
- triant **què cal tenir present** i **quins documents de l'índex** mantenir carregats;
- o bé **redactant nous índex i documents**, o **nous índex dins dels sub-documents**, per afinar la selecció.

No s'esborra res del disc: només es tria què es té present a la memòria activa en aquell moment.

---

## 4. Procediment operatiu (per cada tasca)

1. Mantenir sempre presents les **normes transversals** de l'índex principal.
2. Identificar el/s **tema/es** que la tasca toca i carregar-ne el/s **concentrador/s**.
3. Obrir els **fitxers de detall** només quan la tasca concreta els necessiti.
4. En afegir o ampliar documents, **comprovar la mida**; si se supera 300k, subdividir abans de continuar.
5. Si la memòria real en ús passa de 350k, fer la **revisió de selecció** del punt 3.2.
6. Quan un fet nou és durador: desar-lo al fitxer de detall que li toca, enllaçar-lo des del concentrador del tema, i —si és una norma transversal— afegir-lo també a l'índex principal.

---

## 5. Plantilles

A la carpeta [`plantilles/`](plantilles/):
- `index-principal.md` — esquelet de l'índex principal (nivell 1).
- `concentrador-tema.md` — esquelet d'un concentrador temàtic (nivell 2).
- `document-detall.md` — esquelet d'un fitxer de detall (nivell 3).

---

## 6. Com ho implementa un agent (p. ex. Codex)

1. Crear (o adaptar) el seu **índex principal** amb les dues parts: normes transversals + índex temàtic, usant `plantilles/index-principal.md`.
2. Per a cada tema real del seu treball, crear un **concentrador** `tema-*.md` amb `plantilles/concentrador-tema.md`, amb un `description` que funcioni com a disparador de recuperació.
3. Moure el detall existent a **fitxers de detall** enllaçats des del concentrador corresponent.
4. Adoptar les **dues regles de llindar** (300k en disc, 350k en memòria real) com a rutina de manteniment.
5. En cada tasca, seguir el **procediment operatiu** del punt 4: transversals sempre, concentrador del tema, detall sota demanda.

L'objectiu final: que l'índex principal i cada document quedin prims, que el pes es reparteixi en l'arbre, i que la memòria real només carregui la branca que la feina necessita.

## Llicència i autoria

La documentació i les plantilles es comparteixen sota CC BY-NC-SA 4.0, amb reconeixement de Daniel Callís Morales i només per a finalitats no comercials. Les adaptacions compartides han de mantenir la mateixa llicència o una de compatible admesa. Vegeu [llicència i condicions](LICENSE.md).

## Noves versions

Per rebre avisos voluntaris i trobar la versió vigent, vegeu [actualitzacions](REBRE_ACTUALITZACIONS.md). Els avisos requereixen subscripció voluntària i una release publicada; descarregar fitxers no activa notificacions.
