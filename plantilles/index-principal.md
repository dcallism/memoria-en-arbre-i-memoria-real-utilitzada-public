# Índex de memòria

Nomenclatura: la memòria documental és la **"memòria en arbre"**; el context viu carregat en cada moment és la **"memòria real utilitzada"**. La memòria en arbre és un sistema de tres nivells (vegeu README).

## Normes transversals (sempre actives)

- **<norma 1>:** <resum en una línia>. → [[fitxer-norma-1]]
- **<norma 2>:** <resum en una línia>. → [[fitxer-norma-2]]
- …

## Índex temàtic (concentradors)

- **<Tema A>** — <quan el consulto>. → [[tema-a]]
- **<Tema B>** — <quan el consulto>. → [[tema-b]]
- …

## Manteniment

- Fet nou → al fitxer de detall que li toca + enllaç des del concentrador del tema; si és transversal, també a dalt.
- Tema nou → un concentrador `tema-*.md` + una línia a l'índex temàtic.
- **Llindar 300k tokens/document (disc):** subdividir en info transversal + índex a sub-documents. → [[norma-300k]]
- **Llindar 350k tokens (memòria real en ús):** descarregar de la memòria activa les branques que ara no calen; o nous índex/subíndex. → [[norma-350k]]
