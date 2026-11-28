Beerox 3D

Beerox è un personaggio in 3D che vive in una sola pagina HTML. Lei ha i capelli ricci che si muovono, un occhio con la pupilla nera che segue il dito o il mouse, sei emozioni con transizioni fluide e una chat collegata a Gemini. Quando parla, si presenta sempre come Beerox.

Non serve installare niente: è un unico file, index.html (circa 5 MB), con modello 3D e texture già incorporati. Non usa librerie esterne.

Cosa fa
Modello 3D disegnato in WebGL2, ricavato dal file Untitled.glb.
Capelli animati: oscillazione continua, inerzia (ritardano e rimbalzano quando la testa si muove) e un movimento diverso per ogni emozione (saltano, cadono, si gonfiano, si inclinano).
Sei emozioni: Neutral, Happy, Sad, Surprised, Listening, Thinking. Ognuna ha una posa della testa, uno sguardo, palpebre e dimensione della pupilla propri. Il passaggio da una all'altra è una dissolvenza di circa mezzo secondo, con uno scossone ai capelli.
Occhi: la pupilla segue il mouse o il tocco, resta sempre dentro l'occhio, e l'occhio sbatte le palpebre ogni tanto.
Chat con Beerox tramite Gemini. Lei risponde sempre al femminile e non si definisce mai un robot: nella prima risposta, o quando le chiedi chi è, delle sue emozioni o dei suoi capelli, comincia con "Hi, I am Beerox!" e poi continua. Mentre pensa o risponde, cambia emozione da solo.
Suoni: un mugolio ("babble") diverso per ogni emozione e per le risposte. L'icona dell'altoparlante accanto alla casella di testo li attiva o spegne.
Dettatura con il pulsante Speak, dove il browser la supporta.
Come usarlo
Apri index.html in un browser moderno (Safari, Chrome, Edge, Firefox).
Tocca una icona di emozione per cambiare lo stato.
Per chiacchierare, scrivi la chiave Gemini nel campo "Gemini API" e premi Save. Poi scrivi un messaggio e premi Send.
Chiave Gemini

La chiave si ottiene gratis da Google AI Studio. Viene salvata solo nel browser di chi la inserisce (nello spazio locale del browser) e va direttamente a Google: non è scritta nel file e non passa da nessun altro server. Il modello predefinito è gemini-flash-lite-latest: puoi cambiarlo nel campo accanto alla chiave.

Pubblicarlo su GitHub Pages
Crea un repository e carica il file con il nome index.html.
Vai in Settings, poi Pages, scegli "Deploy from a branch", ramo main, cartella / (root), e salva.
Dopo uno o due minuti il sito è su https://tuonome.github.io/nome-repo/.
Su iPhone, in Safari, usa Condividi e "Aggiungi alla schermata Home" per averlo come app.

Nota: con GitHub Pages il sito è pubblico anche se il repository è privato (salvo piani Enterprise). Per un accesso con password si possono usare Cloudflare Pages con Access o Netlify con password.

Telefono e riquadri incorporati (Canva e simili)
Tema scuro automatico sui telefoni, con testi più grandi e chiari.
Tastiera: aperto direttamente nel browser, l'immagine resta ferma in alto e solo la casella di testo sale con la tastiera. Toccando l'immagine, la tastiera si chiude. Con la tastiera aperta pulsanti e chiave Gemini si nascondono per lasciare spazio ai messaggi.
Dentro un riquadro (iframe) il browser non comunica l'altezza della tastiera. Su telefono la pagina usa quindi un layout compatto: immagine più piccola, messaggi, casella di testo, e sotto pulsanti e chiave. Il comportamento dipende da come l'app che ospita la pagina gestisce la tastiera.
Suono su iPhone: l'audio parte dopo il primo tocco sulla pagina. Con l'interruttore del silenzioso attivo alcuni iPhone possono zittire la pagina. Se non senti niente, controlla l'interruttore, il volume e l'icona dell'altoparlante.
Come è fatto

Tutto è in index.html:

Modello: geometria compatta (posizioni, normali, UV, indici) più texture JPEG, codificati in base64. La testa con i capelli è una sola mesh; i due occhi e la pupilla sono oggetti separati.
Capelli: lo shader sposta i vertici con due livelli di onde (grandi e lente, più una vibrazione piccola per ogni ricciolo). I ricci esterni si muovono più di quelli vicini alla testa, e vicino agli occhi molto meno, per non coprirli. Una molla simula l'inerzia.
Palpebre: dipinte sulle sfere degli occhi dallo shader.
Emozioni: parametri per stato (posa, capelli, occhi) uniti con una dissolvenza.
Audio: sintesi con Web Audio (nessun file audio), con amplificatore e limitatore.
Cose che si possono modificare

Nel codice dentro index.html:

PUPIL_EYE: quale occhio ha la pupilla (1 = a destra dello schermo, 0 = a sinistra).
Il limite dello sguardo: il valore .52 nella riga che calcola L, per far muovere la pupilla di più o di meno.
La variazione di grandezza della faccia tra emozioni: il fattore .2 nella scala della testa. A 0 la faccia non cambia mai dimensione.
I parametri delle emozioni: l'oggetto P (ampiezza capelli, caduta, sguardo, palpebre, pupilla) e la funzione pose (movimento della testa).
Il modello Gemini predefinito: gemini-flash-lite-latest.
La personalità di Beerox: il testo RULES nel codice, che dice a Gemini come si chiama, come parla e quando deve presentarsi.
Limiti noti
Serve WebGL2 (tutti i browser moderni).
Il modello non ha ossa né forme di animazione: i capelli si muovono solo tramite lo shader, quindi non hanno una fisica reale.
La voce è solo il "babble": non legge le risposte a parole.
Dentro app di terze parti (Canva e simili) tastiera e audio dipendono da come l'app incorpora la pagina.
