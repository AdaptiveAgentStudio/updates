# Sideral Focus 5.1

Autofocus della camera di ripresa per N.I.N.A. 3.2 x64 su Windows. Il motore selezionabile in N.I.N.A. si chiama **FocusGuard**. Il fuoco del tubo guida rimane in Sideral Bridge Beta.

[Scarica Sideral Focus per Windows](https://adaptiveagentstudio.github.io/updates/) · [Release 5.1.0](https://github.com/AdaptiveAgentStudio/updates/releases/tag/v5.1.0)

## Aggiornamento

- Con Sideral Focus 5.0 apri N.I.N.A. con la rete disponibile. Quando appare l’avviso di aggiornamento pronto, chiudi e riapri N.I.N.A. prima di iniziare le riprese. In Plugin verifica la versione 5.1.0. Il canale dedicato è `focus.json`.
- Se hai ancora il pacchetto combinato 4.x, aggiorna prima [Sideral Bridge Beta](https://github.com/AdaptiveAgentStudio/guida-nina-updates) alla 0.2.0-beta.1 o successiva. Dopo il riavvio di N.I.N.A., con aggiornamenti automatici attivi, Bridge prepara la migrazione di Focus. Attendi la notifica e riavvia ancora. Il canale `channel.json` resta dedicato ai client 4.x.
- Per la prima installazione chiudi N.I.N.A. e avvia il setup. In Opzioni → Imaging → Auto Focus scegli FocusGuard. Verifica dispositivi, limiti del focheggiatore e filtri del profilo.

## Cosa cambia

La verifica in posizione usa tre pose e confronta l’HFR sia con l’ultima lettura valida sia con il minimo misurato. Il riferimento viene scelto per profilo, configurazione ottica, filtro e lato della montatura. Se occorre misurare la curva e il riferimento recente è compatibile, il motore può misurare cinque posizioni locali. Un minimo incerto o al bordo richiede di ampliare la ricerca. Se c’è tempo per approfondire una curva poco distinta, il motore misura ulteriori posizioni. Il ritorno e la conferma restano obbligatori per accettare una nuova curva.

La modalità rapida può fermarsi a due pose soltanto sui fianchi lontani dal minimo, quando il rilevatore di N.I.N.A. e il controllo regionale sono concordi. Il minimo richiede sempre tre pose. Puoi disattivare l’ottimizzazione in **Impostazioni e filtri** per il profilo attivo.

## Il pannello Imaging

| Scheda | Cosa controllare |
| --- | --- |
| Panoramica | Posizione, temperatura, HFR verificato, andamento delle LIGHT, guida ed esportazione |
| Autofocus | Sonde, mediana, punti esclusi, dettaglio del minimo e conferma |
| Diagnostica e storico | Risultati delle ultime 48 ore, conteggio delle pose e avvisi di ripetibilità |
| Qualità ottica | HFR regionale al centro e ai quattro angoli, rapporto degli assi e spostamento tra LIGHT compatibili |
| Apprendimento | Minimi per configurazione, intervallo termico, passi per grado ed errore della previsione |
| Impostazioni e filtri | Parametri del profilo N.I.N.A. e preferenza locale per i fianchi della curva |
| Uso in sequenza | Indicazioni di configurazione e verifica |

Il valore HFR delle singole zone deriva da un campione di stelle isolate sul sensore. Va confrontato tra zone della stessa posa. L’HFR globale proviene dal rilevatore selezionato in N.I.N.A. Una misura assente appare con un trattino.

Focus confronta LIGHT con lo stesso campo, configurazione, filtro e durata. L’allungamento delle stelle, una deriva apprezzabile o una guida incompleta possono sospendere il confronto. Lo spostamento tra due pose è diagnostico. La correzione della guida spetta al motore di guida. Dopo un dither o un cambio lato occorre una nuova coppia valida.

Le sequenze esistenti conservano i propri trigger. Se N.I.N.A. richiede l’autofocus, Focus esegue almeno il controllo ottico. Per confrontare i risultati apri **Panoramica → Esporta diagnostica fuoco** entro 48 ore. Lo ZIP contiene il riepilogo e le misure degli autofocus. Include i campioni termici usati per la previsione, lo scarto dal minimo quando verificabile e i tempi relativi degli eventi comunicati da N.I.N.A. Le fasi possono sovrapporsi e dipendono dal driver. I dati restano locali.

Per valutare la velocità confronta separatamente le riconferme, le scansioni locali e quelle complete. Per valutare la qualità confronta tre LIGHT equivalenti prima e dopo l’autofocus sullo stesso lato del meridiano. Il controllo della guida rimane indipendente.

AnonymouS
