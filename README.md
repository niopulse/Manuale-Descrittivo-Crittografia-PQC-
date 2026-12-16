# Manuale di Crittografia Post-Quantum (PQC)

Guida di ripasso personale, divisa in livelli: si parte dalle basi della crittografia classica e si arriva alla migrazione pratica su Linux e reti. Ogni livello aggiunge un pezzo; non serve la matematica profonda per capire e usare la PQC in ambito IT.

**Indice dei livelli**

- [Livello 0 — Ripasso: la crittografia classica](#livello-0--ripasso-la-crittografia-classica)
- [Livello 1 — Perché serve: la minaccia quantistica](#livello-1--perché-serve-la-minaccia-quantistica)
- [Livello 2 — I nuovi algoritmi standard](#livello-2--i-nuovi-algoritmi-standard)
- [Livello 3 — Come funzionano (senza dimostrazioni)](#livello-3--come-funzionano-senza-dimostrazioni)
- [Livello 4 — PQC nella pratica: Linux, SSH e TLS](#livello-4--pqc-nella-pratica-linux-ssh-e-tls)
- [Livello 5 — Migrazione e lavoro](#livello-5--migrazione-e-lavoro)
- [Comandi rapidi da terminale](#comandi-rapidi-da-terminale)
- [Glossario rapido](#glossario-rapido)
- [Domande da colloquio](#domande-da-colloquio)

---

## Livello 0 — Ripasso: la crittografia classica

Prima dei computer quantistici, tre mattoni da avere chiari.

### Crittografia simmetrica
Una sola chiave segreta, usata sia per cifrare sia per decifrare. Veloce, adatta a grandi quantità di dati.
- **AES** è lo standard: chiavi da 128, 192 o 256 bit.
- Problema: come si scambiano la chiave le due parti senza che qualcuno la intercetti? Qui entra l'asimmetrica.

### Funzioni hash
Trasformano un dato di qualsiasi dimensione in un'impronta di lunghezza fissa. Non si può tornare indietro.
- **SHA-256** produce 256 bit. Serve per integrità (verificare che un file non è cambiato), firme, password (con sale e funzioni lente).
- Proprietà: stessa entrata, stessa impronta; un bit cambiato, impronta completamente diversa; trovare due dati con la stessa impronta deve essere impraticabile.

### Crittografia asimmetrica (a chiave pubblica)
Due chiavi legate matematicamente: la **pubblica** si può distribuire a tutti, la **privata** resta segreta.
- Cifrare con la pubblica → decifra solo chi ha la privata (riservatezza).
- Firmare con la privata → chiunque verifica con la pubblica (autenticità e integrità).
- Scambio di chiavi: due parti creano una chiave simmetrica condivisa su un canale pubblico.

I due sistemi classici:
- **RSA**: sicurezza basata sulla difficoltà di fattorizzare numeri enormi (prodotto di due primi grandi).
- **ECC** (curve ellittiche, es. X25519, P-256): sicurezza basata sul logaritmo discreto su curva. Chiavi molto più corte di RSA a parità di sicurezza: 256 bit ECC ≈ 3072 bit RSA.

### Dove vive la crittografia su Linux
- **OpenSSH**: scambio chiavi asimmetrico, poi AES per la sessione. Chiavi in `~/.ssh/`.
- **OpenSSL**: libreria TLS e strumenti a riga di comando.
- **Certificati X.509**: legano una chiave pubblica a un nome (es. un sito), firmati da una CA.
- **TLS 1.3**: il protocollo di HTTPS. Scambio chiavi effimero (X25519), poi AES-GCM o ChaCha20-Poly1305.

Comandi di ripasso:
```bash
ssh-keygen -t ed25519          # crea una coppia di chiavi SSH
openssl x509 -in cert.pem -text -noout   # legge un certificato
openssl s_client -connect esempio.it:443 # guarda la negoziazione TLS
```

**Concetto chiave del livello:** l'asimmetrica classica (RSA, ECC) è lenta e si usa per scambiare chiavi e firmare; la simmetrica (AES) fa il lavoro pesante sui dati.

---

## Livello 1 — Perché serve: la minaccia quantistica

### Qubit in parole semplici
Un bit classico vale 0 o 1. Un **qubit** può stare in una sovrapposizione di stati, e con l'entanglement un computer quantistico esplora certe strutture matematiche in modo esponenzialmente più efficiente. Non è "più veloce in tutto": è devastante solo su problemi specifici — tra cui quelli su cui si basa la crittografia asimmetrica classica.

### I due algoritmi che contano
- **Shor (1994)**: fattorizza numeri e risolve logaritmi discreti in tempo polinomiale. Tradotto: **rompe RSA ed ECC completamente**, a qualsiasi lunghezza di chiave. Aumentare i bit non salva.
- **Grover (1996)**: ricerca in uno spazio non strutturato con radice quadrata dei passi. **Indebolisce** AES e hash: AES-128 diventa come un 64 bit classico. Risposta semplice: chiavi più lunghe (AES-256 resta sicuro).

Regola da ricordare: **l'asimmetrica classica va sostituita, la simmetrica va solo allungata.**

### Harvest now, decrypt later
Il computer quantistico capace di rompere RSA-2048 ("cryptographically relevant") oggi non esiste ancora. Ma un avversario può **registrare oggi** traffico cifrato e **decifrarlo tra anni**, quando la macchina ci sarà. Per dati che devono restare segreti a lungo (sanità, finanza, segreti industriali, dati personali), la migrazione non può aspettare.

### La risposta: PQC
La **crittografia post-quantum** usa problemi matematici che si ritengono difficili anche per i computer quantistici, ma gira su computer normali: è software, non hardware quantistico. Non va confusa con la crittografia quantistica (QKD), che è un'altra cosa.

### Cronologia essenziale
- **2016**: il NIST avvia il concorso pubblico per nuovi standard.
- **2022**: scelti i primi algoritmi (Kyber, Dilithium, SPHINCS+, Falcon).
- **Agosto 2024**: pubblicati gli standard **FIPS 203, 204, 205**.
- **2025**: HQC selezionato come algoritmo di riserva per lo scambio chiavi.
- In arrivo: **FIPS 206** (FN-DSA, da Falcon).

---

## Livello 2 — I nuovi algoritmi standard

Tre standard, due compiti: scambiare chiavi e firmare.

| Standard | Algoritmo | Compito | Base matematica |
|---|---|---|---|
| FIPS 203 | **ML-KEM** (da Kyber) | Incapsulamento chiavi | Reticoli (Module-LWE) |
| FIPS 204 | **ML-DSA** (da Dilithium) | Firme digitali | Reticoli (Module-LWE/SIS) |
| FIPS 205 | **SLH-DSA** (da SPHINCS+) | Firme digitali | Solo funzioni hash |
| FIPS 206 (in arrivo) | **FN-DSA** (da Falcon) | Firme digitali | Reticoli (NTRU) |

### ML-KEM — scambio chiavi
Non cifra messaggi: **incapsula** una chiave simmetrica. Chi riceve genera una coppia di chiavi; chi invia usa la chiave pubblica per produrre un "ciphertext" e una chiave condivisa; chi riceve la recupera con la chiave privata. Da lì in poi si usa AES come sempre.
- Parametri: **ML-KEM-512, 768, 1024** (categorie di sicurezza 1, 3, 5). Il 768 è la scelta più diffusa.
- Chiave pubblica ML-KEM-768: **1.184 byte**. Ciphertext: **1.088 byte**. Confronto: X25519 usa 32 byte. Le dimensioni crescono di circa 30-40 volte.

### ML-DSA — firme
Firma con la chiave privata, verifica con la pubblica, come RSA/ECDSA ma su reticoli.
- Parametri: **ML-DSA-44, 65, 87**.
- Firma ML-DSA-65: circa **3.3 KB**; chiave pubblica circa **1.9 KB**. Una firma ECDSA P-256 è 64 byte: qui siamo a 50 volte tanto.

### SLH-DSA — firme basate su hash
Nessuna ipotesi matematica nuova: sicurezza ridotta a quella delle funzioni hash. È il piano B se i reticoli dovessero cadere.
- Prezzo: firme enormi, da **8 KB a 50 KB** secondo i parametri, e firma più lenta.
- Uso tipico: firme a lunga vita dove la dimensione conta poco (firmware, archivi).

### Le conseguenze pratiche delle dimensioni
- Handshake TLS più pesanti: più byte, possibili frammentazioni, problemi con MTU e middlebox vecchi.
- Certificati più grandi: catene X.509 con firme ML-DSA pesano decine di KB.
- Smart card, HSM e dispositivi embedded devono gestire chiavi e firme molto più grandi.
- Prestazioni di calcolo: in genere buone, spesso paragonabili o migliori di RSA.

**Concetto chiave del livello:** la PQC non cambia l'architettura (scambio chiavi + AES, firme + hash), cambia gli algoritmi asimmetrici e fa crescere molto le dimensioni.

---

## Livello 3 — Come funzionano (senza dimostrazioni)

### Reticoli in parole semplici
Un **reticolo** è una griglia regolare di punti in molte dimensioni (centinaia o migliaia). Il problema difficile: dato un punto fuori griglia, trovare il punto della griglia più vicino; oppure trovare il vettore più corto della griglia. In 2 dimensioni è banale, in 1000 dimensioni è impraticabile anche per un computer quantistico, per quanto ne sappiamo.

### LWE: equazioni con rumore
**Learning With Errors**: si pubblicano tante equazioni lineari con un piccolo errore casuale aggiunto. Senza errore si risolverebbero con l'algebra; con l'errore, recuperare il segreto diventa il problema difficile. ML-KEM e ML-DSA usano la versione "a moduli" (**Module-LWE**), che lavora con polinomi e rende chiavi e calcoli più efficienti.

Analogia utile: è come pubblicare il risultato di tante somme con qualche centesimo di rumore: chi conosce il segreto toglie il rumore, chi non lo conosce non riesce a risalire ai numeri veri.

### Firme basate su hash
SLH-DSA costruisce alberi di Merkle di chiavi monouso basate su hash: firmare significa rivelare pezzi di preimmagini, verificare significa ricalcolare gli hash fino alla radice pubblica. Sicuro finché SHA-256/SHAKE reggono, ma le firme sono grandi perché contengono molti pezzi di albero.

### Cosa NON fare
- **Non implementare algoritmi da zero** in produzione: si usano librerie verificate (liboqs, OpenSSL recente, BoringSSL). Gli errori tipici sono nei dettagli: tempi di esecuzione, casualità, gestione della memoria.
- Non studiare gli algoritmi caduti (SIKE, Rainbow) se non per sapere che esistono e perché sono stati rotti durante il concorso: la lezione è che la crittanalisi pubblica conta.

**Concetto chiave del livello:** per lavorare in IT basta sapere su quale problema si basa ciascun algoritmo e perché si ritiene resistente; le dimostrazioni sono materia da ricercatori.

---

## Livello 4 — PQC nella pratica: Linux, SSH e TLS

### Approccio ibrido
Nella transizione si combinano **classico + post-quantum** nello stesso scambio: la chiave di sessione deriva da entrambi. Se uno dei due cade, l'altro protegge ancora. È la strategia raccomandata da NIST, NSA ed ENISA per gli anni di migrazione.

### OpenSSH
- Da anni supporta lo scambio ibrido **sntrup761x25519** (Streamlined NTRU Prime + X25519), attivo di default nelle versioni recenti.
- Le versioni più nuove aggiungono **mlkem768x25519**.
- Comandi utili:
```bash
ssh -Q kex                 # algoritmi di scambio chiavi supportati
ssh -vvv utente@host       # nel debug si vede l'algoritmo negoziato
```
Cerca nel debug una riga tipo `kex: algorithm: sntrup761x25519-sha512` o `mlkem768x25519-sha256`: se c'è, la sessione è già ibrida post-quantum.

### TLS 1.3
- Lo scambio ibrido diffuso è **X25519MLKEM768**: X25519 classico più ML-KEM-768.
- Chrome e altri browser lo negoziano già con molti siti; lato server lo supportano BoringSSL, OpenSSL 3.5+ e le principali CDN.
- Verifica pratica:
```bash
openssl s_client -connect esempio.it:443 -groups X25519MLKEM768
```
Se la connessione riesce e il gruppo negoziato è quello, il server parla già PQC ibrida.

### Crypto-agility
La capacità di **cambiare algoritmo senza rifare il sistema**: configurazioni centralizzate, librerie aggiornabili, niente algoritmi cablati nel codice. La migrazione PQC è il primo grande test di crypto-agility per aziende e PA: chi l'aveva già, migra in settimane; chi no, in anni.

### Errori da evitare
- Confondere "post-quantum" con "quantistico": la PQC gira su server normali.
- Pensare che basti aggiornare il browser: serve anche il lato server, i certificati e le firme.
- Dimenticare le firme: lo scambio chiavi ibrido è avanti, le firme PQC nei certificati sono la parte più lenta della migrazione.

**Concetto chiave del livello:** su Linux la PQC è già qui in forma ibrida (SSH e TLS); il lavoro IT è verificarla, abilitarla e mantenerla aggiornata.

---

## Livello 5 — Migrazione e lavoro

### Inventario crittografico
Primo passo in azienda: sapere **dove** si usa la crittografia asimmetrica.
- TLS in ingresso e in uscita, VPN, SSH, firme di documenti e codice, certificati interni, smart card, backup cifrati, protocolli di posta (S/MIME, DKIM).
- Per ognuno: algoritmo, lunghezza chiave, vita utile dei dati protetti, fornitore/libreria.

### Priorità
1. Dati a **lunga vita** prima: sanità, finanza, PA, segreti industriali (rischio harvest now, decrypt later).
2. Sistemi esposti su Internet (TLS pubblico, VPN).
3. Firme a lunga validità (documenti, firmware): una firma RSA verificata tra 15 anni non varrà più nulla se RSA cade.

### Linee guida e scadenze
- **NIST**: standard FIPS 203/204/205; deprecazione pianificata degli algoritmi classici vulnerabili verso il 2030-2035.
- **NSA CNSA 2.0**: per i sistemi di sicurezza nazionale USA, transizione con tappe tra 2025 e 2033.
- **ENISA / UE**: raccomandazioni per gli Stati membri, migrazione ibrida come percorso.
- Le date esatte cambiano: al colloquio conta mostrare di conoscere la direzione, non recitare scadenze.

### Come parlarne a un colloquio junior
Struttura in quattro frasi:
1. **Problema**: Shor rompe RSA ed ECC; Grover indebolisce AES, che si allunga.
2. **Standard**: ML-KEM per le chiavi, ML-DSA e SLH-DSA per le firme (FIPS 203/204/205, 2024).
3. **Pratica**: transizione ibrida già attiva in OpenSSH e TLS 1.3; chiavi e firme molto più grandi.
4. **Metodo**: inventario crittografico, priorità ai dati a lunga vita, crypto-agility.

---

## Comandi rapidi da terminale

**Verificare cosa supporta il sistema**
```bash
openssl version
ssh -Q kex | grep -iE 'sntrup|mlkem'
openssl list -kem-algorithms          # OpenSSL 3.5+
openssl list -signature-algorithms    # OpenSSL 3.5+
```

**Generare chiavi PQC (OpenSSL 3.5+)**
```bash
openssl genpkey -algorithm ML-KEM-768 -out kem.pem
openssl genpkey -algorithm ML-DSA-65 -out firma.pem
openssl pkey -in firma.pem -pubout -out firma_pub.pem
```

**Firmare e verificare un documento**
```bash
openssl dgst -sha256 -sign firma.pem -out doc.sig documento.txt
openssl dgst -sha256 -verify firma_pub.pem -signature doc.sig documento.txt
```

**Controllare la PQC nelle connessioni**
```bash
ssh -vvv utente@host                                   # cerca: kex: algorithm
openssl s_client -connect esempio.it:443 -groups X25519MLKEM768
```

**Classici da non dimenticare**
```bash
ssh-keygen -t ed25519
openssl x509 -in cert.pem -text -noout
```

---

## Glossario rapido

- **AES** — cifrario simmetrico standard; con chiave 256 bit resiste anche a Grover.
- **CA** — autorità di certificazione, firma i certificati X.509.
- **Ciphertext** — nel ML-KEM, il dato che trasporta la chiave incapsulata.
- **Crypto-agility** — capacità di sostituire algoritmi senza riprogettare il sistema.
- **ECC** — crittografia a curve ellittiche; rotta da Shor.
- **Harvest now, decrypt later** — registrare oggi traffico cifrato per decifrarlo col quantistico domani.
- **Ibrido** — scambio chiavi classico + post-quantum combinati.
- **KEM** — Key Encapsulation Mechanism: incapsula una chiave simmetrica con una chiave pubblica.
- **LWE / Module-LWE** — problema dei reticoli con rumore, base di ML-KEM e ML-DSA.
- **ML-DSA** — firme post-quantum su reticoli (FIPS 204).
- **ML-KEM** — incapsulamento chiavi post-quantum su reticoli (FIPS 203).
- **PQC** — crittografia post-quantum: algoritmi classici resistenti ai computer quantistici.
- **Qubit** — unità di informazione quantistica.
- **Reticolo** — griglia di punti in alta dimensione; trovare il vettore più corto è il problema difficile.
- **RSA** — asimmetrica basata sulla fattorizzazione; rotta da Shor.
- **Shor / Grover** — algoritmi quantistici: il primo rompe RSA/ECC, il secondo indebolisce AES/hash.
- **SLH-DSA** — firme post-quantum basate solo su hash (FIPS 205).
- **X25519MLKEM768** — scambio ibrido TLS più diffuso.

---

## Domande da colloquio

1. **Perché la PQC serve adesso se il computer quantistico non c'è ancora?**
   Harvest now, decrypt later: i dati registrati oggi saranno decifrabili domani; i dati a lunga vita vanno protetti subito.

2. **Shor e Grover: differenza pratica?**
   Shor rompe RSA/ECC del tutto (va sostituita l'asimmetrica); Grover dimezza la sicurezza effettiva di AES/hash (basta allungare le chiavi, AES-256).

3. **Quali sono gli standard NIST e a cosa servono?**
   FIPS 203 ML-KEM per incapsulare chiavi, FIPS 204 ML-DSA e FIPS 205 SLH-DSA per le firme.

4. **Perché si usa l'approccio ibrido?**
   Classico + post-quantum insieme: se uno dei due viene rotto, l'altro continua a proteggere; riduce il rischio durante la transizione.

5. **Qual è il costo pratico più evidente della PQC?**
   Le dimensioni: chiavi, ciphertext e firme passano da decine di byte a kilobyte, con effetti su handshake, certificati e dispositivi.

6. **Dove la PQC è già attiva su Linux?**
   OpenSSH con scambio ibrido sntrup761x25519 (e mlkem768x25519 nelle versioni nuove); TLS 1.3 con X25519MLKEM768 in browser e server aggiornati.

7. **Primo passo di una migrazione in azienda?**
   Inventario crittografico: dove si usano RSA/ECC, con quali librerie e per dati con quale vita utile; poi priorità e crypto-agility.
