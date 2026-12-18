---
name: carvix-thumbnail
description: Metodo per studiare le miniature di un canale YouTube con vidIQ, NexLev o tutti e due, e decidere quali fare o rifare. Legge il CTR vero dei video da YouTube Studio, guarda le miniature dei video outlier sullo stesso tema e i test A/B degli altri canali, ne ricava cosa funziona e scrive i prompt per un generatore di immagini (2 varianti per il "Test e confronto" di YouTube). Usala ogni volta che si parla di miniature, copertine, thumbnail, CTR, impressioni basse, "Test e confronto", un video che YouTube non spinge, o prima di preparare la miniatura di un video nuovo, anche se l'utente non dice "ricerca".
---

# CARVIX Thumbnail — ricerca miniature

Spesso il limite di un canale non è la qualità dei video ma il pacchetto: miniatura e titolo. Il segnale tipico: video con una fidelizzazione simile, ma uno raccoglie decine di migliaia di impressioni con un CTR alto e gli altri si fermano a poche migliaia con un CTR basso. Con un CTR basso YouTube propone il video a meno persone, e il giro si chiude. Una miniatura migliore è la leva più economica che c'è. Questa skill la decide con i dati, non a gusto.

Se nel progetto c'è già uno studio precedente (per esempio `ricerche/AAAA-MM-GG_studio_miniature.md`), rileggilo prima di iniziare e confronta i nuovi dati con i suoi.

## Strumenti: vidIQ, NexLev o tutti e due
All'inizio guarda quali connettori sono attivi: gli strumenti di vidIQ iniziano con `vidiq_`; quelli di NexLev hanno nomi come `youtube_channel_videos`, `get_similar_thumbnails`, `get_video_ab_tests`. Di' all'utente quali hai trovato e usa quelli che ci sono.

| Cosa serve | vidIQ | NexLev | Senza connettori |
|---|---|---|---|
| Impressioni e CTR del canale | `vidiq_channel_analytics_extended`, `report: "thumbnail_ctr"` (serve l'estensione vidIQ per Chrome) | non li dà | l'utente li copia da YouTube Studio (Statistiche → Contenuti) o ne esporta il file |
| "Test e confronto" del canale | `vidiq_channel_analytics_extended`, `report: "ab_tests"` | `get_video_ab_tests` con `channelId`, solo se il canale è tra quelli che NexLev segue | YouTube Studio |
| Elenco dei video del canale | `vidiq_user_videos` | `youtube_channel_videos` (dà anche i link delle miniature) | i link dei video: l'id è la parte dopo `v=` |
| Vedere le miniature | `vidiq_get_images`, `kind: "youtube_video"`, fino a 10 per chiamata | scaricare i link delle miniature e aprirli come immagini | scaricare `https://i.ytimg.com/vi/<id>/maxresdefault.jpg` (o `hqdefault.jpg` se manca) e aprirla |
| Outlier sullo stesso tema | `vidiq_outliers` | `faceless_outliers_videos` (solo canali senza volto), `search_viral_videos_small_channels` (ultimi 90 giorni, canali piccoli), `youtube_channel_outliers` (i video migliori di un canale preciso) | — |
| Miniature simili a un'idea | `vidiq_similar_thumbnails` | `get_similar_thumbnails` (da una descrizione o dal link di un'immagine) | — |
| Cambi di miniatura che hanno funzionato | `vidiq_title_thumbnail_wins` | `get_video_ab_tests` sui canali concorrenti: le varianti provate e quella rimasta online alla fine del test | — |

Se ci sono tutti e due: vidIQ per i dati di Studio, e per la ricerca sugli altri canali quello che costa meno nel piano dell'utente. I test A/B dei concorrenti (`get_video_ab_tests`) li dà solo NexLev e valgono oro: dicono quale miniatura un canale ha tenuto dopo averne provate due o tre.

## Regole che non cambiano
- **La skill prepara i prompt, l'immagine la genera l'utente** con il suo strumento (per esempio ChatGPT). Non generare miniature con servizi a pagamento di tua iniziativa: se l'utente lo chiede, prima di' quanto costa e aspetta il suo sì.
- **I connettori consumano crediti.** In vidIQ, quando è stata scritta questa skill: 5 crediti a chiamata per i dati di Studio, gli elenchi di video, gli outlier, i punteggi e i cambi di miniatura; `vidiq_get_images` e `vidiq_balance` gratis. NexLev ha piani diversi: alcuni strumenti (per esempio i dati privati `get_my_*`) funzionano solo con un piano a pagamento, e comunque non danno il CTR. I prezzi cambiano: prima di iniziare leggi il saldo (`vidiq_balance`) e di' all'utente quanto spenderai (uno studio completo con vidIQ: circa 30–60 crediti).
- **Titoli e miniature onesti**:
  - niente parole intere in maiuscolo nel titolo;
  - niente formule da video esagerato ("impossibile" quando non lo è, "scienziati sconvolti", "la NASA conferma");
  - niente domande nella miniatura;
  - la miniatura non promette nulla che il video non mostri.
  Degli altri canali si prende la **composizione**, mai le parole, l'immagine o il logo.

## 1. Leggere i numeri del canale
Con gli strumenti della tabella prendi, per ogni video: impressioni, CTR e i "Test e confronto" in corso o finiti. Con vidIQ:
- `vidiq_channel_analytics_extended` con `report: "thumbnail_ctr"`: impressioni e CTR di ogni video (fino a 50 id; la data `endDate` è esclusa). È il dato più importante.
- `vidiq_channel_analytics_extended` con `report: "ab_tests"`: "notEnoughData" vuol dire che le impressioni sono troppo poche perché YouTube scelga.
- Se l'estensione non risponde: `vidiq_connect_extension`, poi si riprova.

Senza vidIQ, chiedi all'utente di copiare da YouTube Studio impressioni e CTR dei video, oppure di esportare il file della tabella: senza questi numeri la sezione 5 non si può fare.

Guarda anche chi guarda il canale e da quale dispositivo (in Studio, o con gli strumenti di statistiche del connettore): serve per il controllo 1 della sezione 4.

Leggi il CTR insieme alle impressioni: un CTR alto su 1.000 impressioni conta meno di uno medio su 20.000. Un video uscito da meno di 3 giorni è ancora nella fase di prova.

## 2. Guardare le miniature del canale
Aprile come immagini (vedi la tabella). Per ognuna annota: qual è il soggetto e quanto spazio occupa, quante parole ci sono, quanti elementi, se si capisce cosa racconta il video, se gli oggetti veri hanno la forma vera.

## 3. Guardare cosa funziona sullo stesso tema
- Outlier sul tema: con vidIQ `vidiq_outliers` con `keyword`, `minOutlierScore: 3`, `limit: 8`; con NexLev `faceless_outliers_videos` con `query` che descrive il tema e `minOutlierScore: 3`, oppure `search_viral_videos_small_channels`. Se nella tua lingua i video sul tema sono pochi, cerca **in inglese** (`language: "en"` in vidIQ, `languages: ["english"]` in NexLev). Una chiamata per tema.
- Apri le miniature dei 3–4 migliori per visualizzazioni e per numero di volte sopra la media del loro canale.
- Facoltativo: i cambi di miniatura che hanno funzionato. Con vidIQ `vidiq_title_thumbnail_wins` con `summary` sulla nicchia (per esempio "space exploration, astronomy, NASA missions") e `changeType: "thumbnail"`; con NexLev `get_video_ab_tests` sui 2–3 canali più forti del tema, con `includeThumbnails: true` per vedere le varianti.
- Facoltativo, per un video nuovo: `vidiq_similar_thumbnails` o `get_similar_thumbnails` con una descrizione dell'idea, per vedere se è un concetto già visto mille volte.

Cerca cosa si ripete tra i migliori, non il singolo caso. Esempio in un canale di astronomia: sui video della sonda Parker, 3 dei 4 migliori avevano il Sole enorme, la sonda minuscola e un riquadro rosso che la ingrandisce.

## 4. Diagnosi: le cose da controllare
Una miniatura che ne sbaglia due o più va rifatta.

1. **Un solo soggetto famoso, enorme**: occupa metà o due terzi dell'immagine e si riconosce in un attimo, anche su un televisore o su un telefono. "Famoso" vuol dire famoso per il tuo pubblico: se in Studio vedi che molti guardano dalla TV o hanno più di 55 anni, scegli soggetti che conoscono tutti, non solo gli appassionati.
2. **Al massimo un secondo elemento**, solo se racconta la scoperta: un riquadro d'ingrandimento sulla cosa piccola, una linea di distanza, un confronto prima/oggi. Con cinque elementi la miniatura non si legge.
3. **Testo di 1–3 parole, molto grande**, che non copre il soggetto. Se il canale ha uno stile di scritte riconoscibile, tienilo: è il numero di parole che va ridotto.
4. **Contrasto fortissimo**, fondo scuro ma non vuoto: un oggetto piccolo su un fondo nero non dice niente.
5. **La forma vera degli oggetti reali**, sempre con una foto vera come riferimento. Esempi: Parker con lo scudo bianco verso il Sole, Voyager con la parabola e il braccio lungo, Webb con lo specchio a esagoni.
6. **Un concetto concreto**, possibilmente con un numero vero ("7 MINUTI DI TERRORE", "1 GIORNO LUCE"). Niente parole astratte ("NON TORNA", "SVELA", "COS'È").

## 5. Decidere
Soglie indicative: confrontale anche con la media del canale.

| CTR | Decisione |
|---|---|
| 5% o più | tenere; al massimo un test con una variante |
| 4–5% | semplificare: stesso soggetto, meno testo ed elementi |
| sotto il 4% | rifare da zero con la composizione dei migliori |

Ordine: prima i video con un aggancio di calendario vicino (un evento, un anniversario, una notizia), poi quelli con il CTR più basso, poi quelli con più impressioni. Non toccare un video che sta funzionando.

## 6. Scrivere i prompt per il generatore di immagini
Un file di prompt per ogni video (per esempio `miniatura/PROMPT_MINIATURA.md` nella cartella del video), oppure un unico file per più video. Per ogni video:
- **Immagini da allegare**, con i percorsi veri dei file (controlla che esistano): una o due foto vere del soggetto e, per ultima, una miniatura del canale come riferimento per lo stile delle scritte (di solito quella con il CTR migliore).
- **2 varianti che cambiano una cosa sola**: il testo, il soggetto, oppure il riquadro sì/no. Così il "Test e confronto" dice cosa conta. La terza variante è la miniatura attuale.
- **Una "parte comune"** in fondo a ogni prompt, per esempio:
  - scritte grandissime nello stile del canale, solo le parole indicate, nessun logo di enti o marchi, nessuna bandiera;
  - un solo soggetto, contrasto forte, nessun collage;
  - illustrazione cinematografica realistica.
- **Le avvertenze** sugli errori che il generatore fa sul tuo tema: annotali una volta e ripetili in ogni prompt. Esempi in un canale di astronomia:
  - buchi neri senza palla nera;
  - pianeti inventati senza i continenti della Terra;
  - niente oceani dove sono solo un'ipotesi;
  - stelle senza linee di costellazione.
- **La promessa** di ogni variante: in quale punto del video (minuto o capitolo) si trova ciò che la scritta dice. Scegli parole che non facciano pensare a qualcosa che il video non mostra: per esempio "segnale", per una firma chimica, fa pensare agli alieni.

## 7. Cosa consegnare
- Lo studio in un file `ricerche/AAAA-MM-GG_studio_miniature.md` (o dove preferisce l'utente), con questo schema:
  1. i numeri del canale (tabella con CTR, impressioni, test, cosa si vede);
  2. i migliori sullo stesso tema (tabella con titolo, visualizzazioni, volte sopra la media, cosa mostrano) e, se ci sono, i test A/B dei concorrenti;
  3. le regole che ne escono;
  4. le decisioni (tabella con priorità, video, decisione, perché) e come caricarle;
  5. cosa vale per i video nuovi.
- I prompt della sezione 6.
- Nella risposta all'utente:
  - cosa rifare e in che ordine;
  - i crediti spesi e quelli rimasti, connettore per connettore;
  - come caricarle: in "Test e confronto" un test in corso va fermato prima di aggiungere varianti; 3 varianti, cioè l'attuale e le 2 nuove; risultato dopo circa 2 settimane.
- Quando l'utente consegna le miniature: una copia 1280×720 sotto i 2 MB (per esempio con ffmpeg), accanto ai prompt.

## 8. Per un video nuovo
La miniatura si pensa **prima del copione**: se non esiste una miniatura forte (soggetto famoso + concetto in 1–3 parole + promessa del titolo), il tema va ripensato. Poi le varianti si preparano insieme al titolo, controllando che il video mantenga, con il minuto preciso, quello che miniatura e titolo promettono.
