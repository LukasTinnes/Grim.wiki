Play Head. Pausieren. Laufen Lassen, Zurückstellen. Ende Einstellen








Use Case:
- Define eine input stream+zeitlänge
- Define ich mein Network
- Define meine immediate nodes
- Connecte ich die Streams, wie gewollt
- Connecte ich das zu irgendeinem node der als output dient (save/anzeige)
- For t in time: next_step() im network

Node-Types:

- Impuls (Input) Gibt ein Bild aus danach schwarz
- Stream Gibt ein Bild aus für immer
- Delay Stallt eine Zeiteinheit
- Output Save
- Output Display
- “Output converter” (Taked X inputs, je nach format und macht den garbage der rauskommt draus)
- Arithmetic XOR, ADD, SUB, MUL, DIV, MOD

Bildtyp:
> 2d Arrays [[[1, 1, 1],[2, 2, 2] [[1,2,3,4,5,6,]] [[1,2,2,3,3]], [[1,2,3,2,1,3,1,2,3]]
>


```{r, tidy=FALSE, eval=FALSE, highlight=FALSE }
> g’ = initial() for t in zeiteinheiten: nextstep(g)
> Ein Schritt im Graph:
> G ist Graph
> G’ = G.copy()
> for statenode in G’:
> statenode inputs in G.
> Update output in G’
> G = G’

```