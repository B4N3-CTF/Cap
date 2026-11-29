<img align="left" src="https://htb-mp-prod-public-storage.s3.eu-central-1.amazonaws.com/avatars/70ea3357a2d090af11a0953ec8717e90.png" alt="Hack The Box - Cap" width="140">

<h3><img src="images/cap-title.svg" alt="Cap" width="88" height="44"></h3>
<p><strong>Facile · Linux</strong></p>
<br clear="all">

## 01. Ricognizione

### 01.1 — Scansione della rete e delle porte

Abbiamo iniziato la ricognizione della macchina CAP con una scansione Nmap (versione 7.991) all'indirizzo `10.129.226.96`. Prima di interagire con i singoli servizi, volevamo capire quali porte fossero raggiungibili e raccogliere informazioni sulle tecnologie utilizzate dal bersaglio.

```bash
nmap -sS -sU -T4 -A -v 10.129.226.96
```

Abbiamo combinato una scansione TCP SYN (`-sS`) con una scansione UDP (`-sU`), così da ottenere una visione più ampia dei servizi esposti. La tecnica SYN, detta anche half-open, permette di individuare le porte TCP aperte senza completare il procedura di connessione TCP a tre passaggi. Il parametro `-T4` imposta un profilo temporale aggressivo, mentre `-A` abilita il riconoscimento del sistema operativo, l'identificazione dei servizi e delle relative versioni, gli script NSE predefiniti e il traceroute. Con `-v` possiamo seguire più nel dettaglio l'andamento della scansione.

Non avendo indicato un intervallo specifico, Nmap ha esaminato le 1000 porte più comuni per ciascun protocollo, senza quindi effettuare una scansione completa di tutte le porte.

#### Risultati della scansione

Estratto dei risultati originali:

```text
Starting Nmap 7.991 ( https://nmap.org ) at 2026-11-29 11:47 -0500

Nmap scan report for 10.129.226.96
Host is up (0.097s latency).
Not shown: 997 closed tcp ports (reset), 985 closed udp ports (port-unreach)
PORT      STATE         SERVICE         VERSION
21/tcp    open          ftp             vsftpd 3.0.3
22/tcp    open          ssh             OpenSSH 8.2p1 Ubuntu 4ubuntu0.2 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   3072 fa:80:a9:b2:ca:3b:88:69:a4:28:9e:39:0d:27:d5:75 (RSA)
|   256 96:d8:f8:e3:e8:f7:71:36:c5:49:d5:9d:b6:a4:c9:0c (ECDSA)
|_  256 3f:d0:ff:91:eb:3b:f6:e1:9f:2e:8d:de:b3:de:b2:18 (ED25519)
80/tcp    open          http            Gunicorn
| http-methods:
|_  Supported Methods: HEAD OPTIONS GET
|_http-server-header: gunicorn
|_http-title: Security Dashboard
68/udp    open|filtered dhcpc
1048/udp  open|filtered neod2
3664/udp  open|filtered ups-engine
19332/udp open|filtered unknown
20120/udp open|filtered unknown
20710/udp open|filtered unknown
21902/udp open|filtered unknown
32776/udp open|filtered sometimes-rpc16
34861/udp open|filtered unknown
37144/udp open|filtered unknown
42431/udp open|filtered unknown
49193/udp open|filtered unknown
49202/udp open|filtered unknown
62677/udp open|filtered unknown
62699/udp open|filtered unknown
Device type: general purpose|router
Running: Linux 5.X, MikroTik RouterOS 7.X
OS CPE: cpe:/o:linux:linux_kernel:5 cpe:/o:mikrotik:routeros:7 cpe:/o:linux:linux_kernel:5.6.3
OS details: Linux 5.0 - 5.14, MikroTik RouterOS 7.2 - 7.5 (Linux 5.6.3)
Uptime guess: 45.890 days (since Wed Oct 14 15:43:41 2026)
Network Distance: 2 hops
TCP Sequence Prediction: Difficulty=264 (Good luck!)
IP ID Sequence Generation: All zeros
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE (using port 53/tcp)
HOP RTT      ADDRESS
1   59.65 ms 10.10.14.1
2   60.10 ms 10.129.226.96

Nmap done: 1 IP address (1 host up) scanned in 1125.95 seconds
           Raw packets sent: 2550 (117.779KB) | Rcvd: 2103 (118.798KB)
```

#### Riepilogo della scansione

<p align="center">
  <img src="images/recon-scan-summary.svg" alt="Riepilogo della scansione Nmap" width="760">
</p>

#### Analisi tecnica

La parte TCP della scansione ha restituito tre porte aperte, mentre le altre 997 sono risultate chiuse.

| Porta | Stato | Servizio | Versione |
| --- | --- | --- | --- |
| 21/tcp | Aperta | FTP | vsftpd 3.0.3 |
| 22/tcp | Aperta | SSH | OpenSSH 8.2p1 Ubuntu 4ubuntu0.2 |
| 80/tcp | Aperta | HTTP | Gunicorn |

Sulla porta 21 troviamo vsftpd 3.0.3, un server FTP dedicato al trasferimento dei file. Al momento non sappiamo se accetti connessioni anonime o richieda credenziali. La porta 22 ospita invece OpenSSH 8.2p1, che permette l'accesso remoto al sistema. Il riferimento a Ubuntu nel banner è coerente con la natura Linux della macchina.

Il risultato che merita un approfondimento è quello della porta 80. Nmap ha riconosciuto Gunicorn e ha individuato una pagina dal titolo **Security Dashboard**. Questo ci offre un primo indizio sullo insieme delle tecnologie applicative utilizzato dal bersaglio, oltre a suggerire la presenza di un'interfaccia web che sarà interessante esaminare.

La scansione UDP è stata decisamente più lenta. Nmap ha dovuto aumentare progressivamente il ritardo di invio delle sonde a causa delle risposte mancanti, fino a raggiungere in almeno un caso il limite di ritrasmissione. Delle 1000 porte esaminate, 985 sono risultate chiuse e 15 sono state classificate come `open|filtered`. Questa classificazione non dimostra che le porte siano effettivamente aperte, perché l'assenza di una risposta può dipendere anche da un filtro di rete.

Il riconoscimento del sistema operativo ha restituito possibili corrispondenze con Linux 5.x e MikroTik RouterOS 7.x. Non consideriamo queste informazioni come una conferma della distribuzione o della versione del kernel, dal momento che il riconoscimento delle caratteristiche di rete da parte di Nmap produce stime basate sulle risposte di rete.

#### Superficie di attacco

<p align="center">
  <img src="images/recon-attack-surface.svg" alt="Superficie di attacco di CAP con FTP, SSH e HTTP" width="760">
</p>

Abbiamo quindi individuato tre servizi TCP raggiungibili. La scansione ci permette di delineare la superficie di attacco iniziale, ma non è ancora sufficiente per affermare che uno di questi servizi sia vulnerabile.

### 01.2 — Identificazione del server web Gunicorn

#### Funzionamento di Gunicorn

Tra i servizi emersi dalla scansione abbiamo deciso di approfondire Gunicorn, conosciuto anche come Green Unicorn. Si tratta di un server HTTP applicativo open source scritto in Python e progettato per sistemi UNIX/Linux. Viene comunemente utilizzato per rendere accessibili via HTTP applicazioni sviluppate con framework come Flask, Django, Bottle e Pyramid.

È importante non confondere Gunicorn con il framework che ospita. Un framework come Flask si occupa, per esempio, di associare gli URL alle funzioni dell'applicazione e di gestirne la logica, mentre Gunicorn riceve le connessioni HTTP e mette in comunicazione i client con l'applicazione Python. Il banner individuato sulla porta 80 suggerisce quindi uno ambiente applicativo Python, ma non ci permette ancora di stabilire quale framework sia stato utilizzato su CAP.

#### WSGI — Interfaccia tra server web e applicazione

Per comprendere il ruolo di Gunicorn occorre introdurre WSGI, l'interfaccia software standardizzata dalla [PEP 3333](https://peps.python.org/pep-3333/). WSGI definisce il modo in cui un server comunica con un'applicazione Python. Non è un protocollo di rete, ma un'interfaccia tra componenti software.

Quando il server riceve una richiesta HTTP, ne interpreta il contenuto, prepara l'ambiente WSGI e invoca l'applicazione. Quest'ultima elabora la richiesta e restituisce lo stato HTTP, le intestazioni e il corpo della risposta secondo quanto previsto dall'interfaccia.

<p align="center">
  <img src="images/recon-gunicorn-wsgi.svg" alt="Architettura WSGI tipica di Gunicorn" width="760">
</p>

*Il diagramma rappresenta un'architettura tipica. Non abbiamo ancora verificato la presenza di un proxy inverso né identificato il framework della macchina CAP.*

#### Architettura a processi pre-fork

Un altro aspetto interessante di Gunicorn è il modello a processi pre-fork. L'architettura prevede un processo principale, chiamato master o arbiter, che si occupa di supervisionare i worker, gestirne il ciclo di vita e riavviarli quando necessario. Sono i worker ad accettare le connessioni sul socket di ascolto condiviso e a elaborare le richieste HTTP, senza che il master debba fare da intermediario per ogni connessione.

<p align="center">
  <img src="images/recon-gunicorn-workers.svg" alt="Processo principale e processi di lavoro di Gunicorn con socket condiviso" width="760">
</p>

Il comportamento del server varia a seconda del tipo di worker configurato. Nel modello sincrono tradizionale ogni worker elabora una richiesta alla volta. Con gthread, invece, ciascun worker può utilizzare più thread, mentre i worker asincroni, come Gevent, consentono di gestire connessioni concorrenti e operazioni di I/O secondo un modello differente.

Dai risultati della scansione non possiamo ricavare né il numero dei worker di CAP né la modalità con cui sono configurati.

#### Evidenze raccolte su CAP

Torniamo ora alle informazioni raccolte sulla porta 80.

```text
80/tcp    open          http            Gunicorn
| http-methods:
|_  Supported Methods: HEAD OPTIONS GET
|_http-server-header: gunicorn
|_http-title: Security Dashboard
```

Il server risponde sulla porta HTTP standard e restituisce il banner `gunicorn`, senza esporre un numero di versione. Il titolo **Security Dashboard** ci fornisce un indizio sulla natura dell'applicazione, che dovrà comunque essere verificato osservandone il comportamento.

Lo script NSE ha inoltre rilevato i metodi HTTP HEAD, OPTIONS e GET. HEAD consente di ottenere le intestazioni della risposta senza riceverne il corpo, mentre OPTIONS fornisce informazioni sulle opzioni di comunicazione disponibili. GET viene normalmente utilizzato per recuperare una rappresentazione della risorsa richiesta. Queste informazioni riguardano la risorsa esaminata da Nmap e non dimostrano che gli stessi metodi siano gli unici disponibili nell'intera applicazione.

#### Considerazioni sulla sicurezza

Dal punto di vista della sicurezza, individuare il nome del server è soltanto il primo passo. Dobbiamo distinguere eventuali difetti del software Gunicorn dai problemi di configurazione del servizio e dalle vulnerabilità presenti nella logica dell'applicazione.

La documentazione ufficiale raccomanda di utilizzare un proxy inverso negli ambienti di produzione, in particolare in presenza di worker sincroni. Anche la gestione delle intestazioni inoltrate e i privilegi con cui vengono eseguiti i processi sono aspetti importanti. Sul piano applicativo, invece, diventano rilevanti l'autenticazione, l'autorizzazione, il controllo degli accessi alle risorse e la validazione dei dati in ingresso.

Nella ricerca documentale abbiamo preso in considerazione anche le segnalazioni [CVE-2024-1135](https://github.com/advisories/GHSA-w3h3-4rj7-4ph4) e [CVE-2024-6827](https://nvd.nist.gov/vuln/detail/CVE-2024-6827), entrambe relative a problemi di interpretazione delle richieste HTTP riconducibili alla categoria dell'iniezione di richieste HTTP (request smuggling). In assenza della versione esatta di Gunicorn e di informazioni sulla configurazione del servizio, non abbiamo elementi per attribuire questi problemi alla macchina CAP. Si tratta di riferimenti documentali, non di vulnerabilità confermate da test sul bersaglio.

A questo punto l'informazione più utile è la presenza di un'applicazione web verosimilmente sviluppata in Python. Rimangono da identificare il framework, la versione del server e l'architettura effettiva del configurazione dell'ambiente di esecuzione. Sarà il comportamento della Security Dashboard a permetterci di approfondire questi aspetti.

Per approfondire il funzionamento del server abbiamo riportato i riferimenti alla documentazione di Gunicorn ([Architettura](https://gunicorn.org/design/), [Installazione in produzione](https://gunicorn.org/deploy/), [Configurazione](https://gunicorn.org/reference/settings/)) e alla specifica Python [PEP 3333](https://peps.python.org/pep-3333/).

## 02. Enumerazione

## 03. Analisi delle vulnerabilità

## 04. Sfruttamento delle vulnerabilità

## 05. Accesso iniziale

## 06. Acquisizione della flag utente

## 07. Elevazione dei privilegi

## 08. Acquisizione della flag di root

## 09. Catena di attacco

## 10. Mitigazione e contromisure

## 11. Considerazioni finali

## 12. Strumenti e riferimenti
