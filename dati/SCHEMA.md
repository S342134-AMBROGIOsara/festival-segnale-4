
# Scheda dati — Festival Segnale

## 1. Entità

Il sistema utilizza due entità:
- **Evento**: rappresenta un appuntamento del festival.
- **Sede**: rappresenta un luogo in cui si svolgono gli eventi.

## 2. Campi delle entità

### Evento

| Campo | Tipo | Esempio | Descrizione |
|---|---|---|---|
| `id` | Numero intero | `1` | Identificativo univoco dell'evento |
| `titolo` | Stringa | `"Lettere in movimento"` | Nome dell'evento |
| `data` | Stringa (AAAA-MM-GG) | `"2026-06-12"` | Data dell'evento |
| `orario` | Stringa (HH:MM) | `"10:00"` | Ora di inizio |
| `categoria` | Stringa | `"Incontro"` | Tipologia dell'evento |
| `descrizione` | Stringa | `"Come cambia un messaggio..."` | Breve presentazione dell'evento |
| `immagine` | Stringa | `"assets/lettere-in-movimento.svg"` | Percorso dell'immagine |
| `immagine_alt` | Stringa | `"Lettere geometriche disposte su una griglia"` | Testo alternativo dell'immagine |
| `sede_id` | Numero intero | `1` | Identificativo della sede in cui si svolge l'evento |

### Sede

| Campo | Tipo | Esempio | Descrizione |
|---|---|---|---|
| `id` | Numero intero | `1` | Identificativo univoco della sede |
| `nome` | Stringa | `"Officina Nord — Sede centrale"` | Nome della sede |
| `indirizzo` | Stringa | `"Corso Duca degli Abruzzi 24, Torino"` | Indirizzo della sede |

## 3. Chiavi primarie

Entrambe le entità hanno una chiave primaria:
- `Evento.id`: numero intero univoco all'interno degli eventi.
- `Sede.id`: numero intero univoco all'interno delle sedi.

Gli identificativi sono stabili e permettono di riconoscere ogni elemento anche quando vengono modificati gli altri campi.

## 4. Relazione tra le entità

Una sede può ospitare più eventi, mentre ogni evento si svolge in una sola sede.

Il campo `Evento.sede_id` è una chiave esterna che fa riferimento al campo `Sede.id`.

## 5. Quantità dei dati

Il database contiene:
- **6 eventi**
- **3 sedi**

## 6. Aggiornamento dei dati

I dati vengono aggiornati da chi gestisce il sito, modificando i file `eventi.json` e `sedi.json` all'interno della repository del progetto.

Dopo aver salvato le modifiche, i file vengono pubblicati tramite la repository, rendendo disponibili gli aggiornamenti anche sul sito.

## 7. Visualizzazione nella pagina

La pagina `programma.html` legge i dati dai due file JSON e genera automaticamente le schede degli eventi.

Ogni scheda mostra:
- titolo e descrizione;
- data e orario;
- categoria;
- immagine e relativo testo alternativo;
- nome della sede associata.

Il nome della sede viene recuperato collegando `sede_id` dell'evento con `id` della sede. In questo modo le informazioni delle sedi sono mantenute in un unico file.

La pagina gestisce anche il caricamento dei dati, l'assenza di eventi e gli eventuali errori di lettura dei file.

## 8. Schema della relazione Evento–Sede

```mermaid
erDiagram
    SEDE ||--o{ EVENTO : ospita
    SEDE {
        int id PK
        string nome
        string indirizzo
    }
    EVENTO {
        int id PK
        string titolo
        string data
        string orario
        string categoria
        string descrizione
        string immagine
        string immagine_alt
        int sede_id FK
    }
