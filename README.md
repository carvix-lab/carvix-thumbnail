<p align="center"><img src=".claude-plugin/icon.png" width="140" alt="Logo CARVIX"></p>

# CARVIX Thumbnail

Una skill per [Claude Code](https://code.claude.com) che studia le miniature di un canale YouTube con i dati veri e decide quali fare o rifare. È scritta in italiano.

Creata da CARVIX Space Lab insieme a Claude Code, a partire dal metodo usato per le miniature del canale.

## Cosa fa
1. Legge da YouTube Studio le impressioni e il CTR di ogni video e i "Test e confronto" in corso.
2. Guarda le miniature del canale, quelle dei video outlier sullo stesso tema e i test A/B dei canali concorrenti.
3. Le confronta con 6 controlli: soggetto, numero di elementi, testo, contrasto, forma vera degli oggetti, concetto concreto.
4. Decide cosa tenere, semplificare o rifare, e in che ordine.
5. Scrive i prompt per ChatGPT o per un altro generatore di immagini: 2 varianti che cambiano una cosa sola, pronte per il "Test e confronto" di YouTube.

Non genera immagini: i prompt li usi tu, con il tuo strumento.

## Cosa serve
- Claude Code, da terminale o nell'app Claude.
- Almeno uno di questi due connettori, attivo in Claude. Scegli tu quale collegare: la skill usa quelli che trova.

| | vidIQ | NexLev |
|---|---|---|
| Impressioni e CTR del tuo canale | sì, con l'estensione vidIQ per Chrome | no |
| "Test e confronto" del tuo canale | sì | solo se NexLev segue il tuo canale |
| Vedere le miniature | sì | sì, tramite i link delle miniature |
| Video outlier sullo stesso tema | sì | sì |
| Miniature simili a un'idea | sì | sì |
| Test A/B dei canali concorrenti | no | sì: quali miniature hanno provato e quale hanno tenuto |

- Con il solo NexLev, impressioni e CTR li copi tu da YouTube Studio (Statistiche → Contenuti): la skill te li chiede.
- Senza nessun connettore la skill funziona lo stesso, ma in modo ridotto: i numeri li prendi da Studio e la ricerca sugli altri canali non si fa.
- I connettori usano crediti. Con vidIQ uno studio completo ne usa circa 30–60 (prezzi di quando è stata scritta la skill). La skill legge il saldo e ti dice quanto spenderà prima di iniziare.

## Installazione

### Come plugin (consigliato)
In Claude Code scrivi:

```
/plugin marketplace add carvix-lab/carvix-thumbnail
/plugin install carvix-thumbnail@carvix-thumbnail
```

Per gli aggiornamenti: `/plugin marketplace update carvix-thumbnail`.

### A mano
Copia la cartella `skills/carvix-thumbnail` in una di queste:
- `~/.claude/skills/` (su Windows `C:\Users\<nome>\.claude\skills\`) per averla in tutti i progetti;
- `.claude/skills/` dentro un progetto, per averla solo lì.

## Come si usa
Non serve un comando: Claude la usa da solo quando parli di miniature, CTR, impressioni basse o "Test e confronto". Per esempio:
- "Perché i miei video lunghi hanno così poche impressioni?"
- "Studia le miniature del canale e dimmi quali rifare."
- "Prepara due varianti di miniatura per il prossimo video."

Installata come plugin, si può anche chiamare con `/carvix-thumbnail:carvix-thumbnail`.

## Cosa consegna
- Uno studio in Markdown: i numeri del canale, i migliori sullo stesso tema, le regole che ne escono, le decisioni e cosa vale per i video nuovi.
- Un file di prompt per ogni miniatura da rifare.
- Le istruzioni per caricare le varianti nel "Test e confronto".
