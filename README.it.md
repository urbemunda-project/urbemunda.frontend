[English](README.md) | Italiano

# UrbeMunda – Frontend

Frontend UrbeMunda, una web app per segnalare i rifiuti in città e aiutare i servizi di raccolta a gestire le segnalazioni.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white)
![Angular Material](https://img.shields.io/badge/Angular%20Material-757575?logo=angular&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?logo=googlemaps&logoColor=white)
![SPA](https://img.shields.io/badge/SPA-555555)

**Autori:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani)), Salvatore Gesualdo ([@salvatoregesualdo](https://github.com/salvatoregesualdo)), Gledjan Meta ([@GledianMeta](https://github.com/GledianMeta)), Pietro Pappalepore ([@Darkheart298](https://github.com/Darkheart298))

**Periodo:** novembre 2022 – gennaio 2023

## Contesto

Progetto sviluppato in team per il corso **Software Engineering**.

## Funzionalità

- Registrazione e login, anche con Google
- Nuova segnalazione con foto e posizione
- Mappa delle segnalazioni geolocalizzate
- Storico delle proprie segnalazioni
- Dashboard per gli amministratori
- Interfaccia minimale

## Installazione

Requisiti: Node.js e il [backend di UrbeMunda](https://github.com/urbemunda-project/urbemunda.backend) avviato.

```bash
git clone https://github.com/urbemunda-project/urbemunda.frontend.git
cd urbemunda.frontend
npm install
```

Inserisci la tua chiave API di Google Maps in `src/app/configuration.ts` e `src/index.html`.

## Uso

```bash
npm start
```

L'app parte su `http://localhost:4200`.

## Versioni

| Branch | Contenuto |
|---|---|
| [`main`](../../tree/main) | Versione finale |
| [`exam`](../../tree/exam) | Versione presentata all'esame |

## Struttura

```
urbemunda.frontend/
└── src/
    ├── app/
    │   ├── account/      # login e registrazione
    │   ├── pages/        # home, segnalazione, mappa, storico, profilo
    │   ├── components/   # barra e schede
    │   ├── service/      # chiamate al backend
    │   └── interceptor/  # token JWT ed errori
    └── assets/           # logo e sfondo
```

## Licenza

MIT
