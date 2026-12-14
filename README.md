# Necromante · Daggerheart IT

Modulo amatoriale in italiano per Foundry VTT. Include la classe Necromante, le sottoclassi **Veggente della Morte** e **Comandante dei Non Morti**, la comunità **La Veglia di Ossidiana**, il registro dei Servitori, le pedine e le carte.

**Versione 1.3.0** · Foundry VTT 14 dalla build 364 · Sistema [Daggerheart di Foundryborne](https://foundryvtt.com/packages/daggerheart) dalla versione 2.13.6.

## Installazione per il master

1. Apri **Setup → Add-on Modules → Install Module** sul server Foundry.
2. Copia l’indirizzo seguente in **Manifest URL** e premi **Install**.

   ~~~text
   https://raw.githubusercontent.com/DonGabrio/daggerheart-necromante-it/main/module.json
   ~~~

3. Apri il mondo Daggerheart, attiva **Necromante · Daggerheart IT** in **Gestione moduli** e salva le modifiche.
4. Come GM, digita `/verifica-necromante` in chat e controlla la notifica. Trovi la guida nel compendio **Necromante → Guida e carte**. Il comando `/servitori` apre il registro.

Per aggiornare il modulo, fai un backup del mondo e usa **Update** in **Add-on Modules**. Il link del manifesto rimane invariato. Consulta anche la [guida ai moduli di Foundry](https://foundryvtt.com/article/modules/).

## La Veglia di Ossidiana · Novità della 1.3.0

In **Character Setup → Comunità** scegli **La Veglia di Ossidiana** con qualsiasi classe. La scheda riceve un solo **Protocollo di Rianimazione**. L’aggiornamento conserva le comunità già scelte.

1. Se hai almeno uno Slot Armatura segnato, scegli **Riposo breve → Riparare l’armatura · Protocollo** e conferma. Consumi una normale mossa di riposo. Il sistema tira **1d6 + Fascia** una sola volta e ripara prima la tua armatura.
2. Con i punti avanzati puoi liberare **uno slot a testa** a un massimo di **due alleati diversi** con armatura danneggiata. Seleziona solo chi partecipa al riposo. I punti inutilizzati si perdono.
3. Le schede che controlli vengono aggiornate direttamente. Per le altre il GM riceve una richiesta privata in chat e preme **Conferma riparazioni dello sciame** durante il riposo. Se il GM è assente, i proprietari possono liberare manualmente gli slot indicati.

Puoi usare il Protocollo una volta per riposo breve. Se confermi due riparazioni insieme, si risolve per primo. Per usarlo come seconda mossa, risolvi prima la riparazione ordinaria in chat e poi scegli il Protocollo.

## Al tavolo

1. Con il GM connesso, metti sulla scena una pedina collegata al personaggio del Necromante.
2. Premi **Rianima** sulla scheda o digita `/rianima`. Per l’Orda apri **Servitori** e scegli il numero, oppure scrivi `/rianima 3`. Da Veggente specializzato puoi usare `/rianima spettro`.
3. Conferma il tiro. Un successo crea tutte le pedine accanto al PG e segna 1 Stress per Servitore, oppure 2 per lo Spettro. I nomi e le Esperienze si possono personalizzare in seguito.
4. Segna il danno **una volta sola**, sulla pedina oppure nel registro. Quando cambi mappa usa **Porta in scena**. Senza GM usa il registro e richiama le pedine al suo ritorno.

**Se arrivi dalla 1.0**, apri il registro esistente e usa **Porta in scena**. Non ripetere il tiro. Le vecchie pedine manuali restano scollegate. Dopo aver verificato i PF, il GM può ritirarle dalla mappa. I testi di vecchie azioni sulla scheda possono ancora descrivere passaggi manuali già automatizzati.

## Immagini delle pedine nella 1.2.0

Apri **Servitori → Immagini**. In **Applica a** scegli una pedina attiva, premi **Scegli immagine**, controlla l’anteprima e premi **Salva**. Se vuoi usarla anche per le prossime evocazioni dello stesso tipo, spunta **Salva anche come predefinita** prima di salvare.

Puoi cambiare solo la predefinita scegliendo una voce sotto **Evocazioni future**, anche a registro vuoto. Ogni personaggio ha una preferenza separata per Servitori, Spettri e Golem. Le altre pedine attive mantengono il proprio aspetto. Per tornare alla grafica del modulo scegli la pedina o la predefinita, poi **Ripristina originale → Salva**.

Scegli un file sul server Foundry, per esempio un PNG o un WebP. Se non hai i permessi per sfogliare i file, puoi incollare il percorso in Foundry fornito dal GM. Tieni le immagini personali fuori dalla cartella del modulo e lasciale al loro posto. [Guida ai file di Foundry](https://foundryvtt.com/article/file-picker/).

## Funzioni della 1.1.0

- **Servitori** con tre illustrazioni dedicate, permessi di movimento, PF sincronizzati, potenziamento e fusione dell’Orda nel Golem. I PNG del compendio servono come riserva manuale.
- **Veggente** con vantaggio a Conoscenza tramite `/studia-non-morti` e +1 agli attacchi idonei contro non morti riconosciuti. Il GM può cambiare la classificazione di una pedina con `/non-morto`.
- **Comandante** con Scudi di carne in base alle pedine collegate in Mischia. La fusione riutilizza le schede dei Servitori superstiti alla scissione.
- **Riposi** con Trovare un cadavere fra le mosse disponibili. Aggiunge 1 cadavere o 1 + Rango con Collezionista. La scorta è facoltativa se il GM conferma la presenza di resti sul posto.
- **Schede di sottoclasse** con le due illustrazioni delle carte.

La guida nel modulo descrive anche le scelte affidate al tavolo, fra cui la disponibilità dei resti, i bersagli dell’Orda e le perdite alla scissione del Golem.

## Installazione manuale

Scarica [lo ZIP della versione 1.3.0](https://raw.githubusercontent.com/DonGabrio/daggerheart-necromante-it/main/daggerheart-necromante-it-1.3.0.zip). A server spento, estrailo nella cartella dei dati utente in `Data/modules/daggerheart-necromante-it/`. Controlla che al suo interno si trovi direttamente `module.json`, quindi riavvia Foundry e attiva il modulo.

SHA-256 dello ZIP

~~~text
31c4fbb72066e14f51d7b6dd83fc9ee4b8ae4e190b93e277839b5deac4e4f891
~~~

## Crediti

Classe e regole originali di Chapo the Dog. Le illustrazioni delle sottoclassi e delle tre pedine sono state generate con IA per questo adattamento italiano. [Classe originale di Chapo the Dog](https://heartofdaggers.com/homebrew/classes/necromancer/).

Questo adattamento è indipendente e non ufficiale. I test coprono compendi, registro, tiri e pedine con servizi di Foundry simulati. La verifica in un mondo attivo resta da eseguire.
