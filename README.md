<img align="left" src="https://htb-mp-prod-public-storage.s3.eu-central-1.amazonaws.com/avatars/70ea3357a2d090af11a0953ec8717e90.png" alt="Hack The Box - Cap" width="140">

<h3><img src="images/cap-title.svg" alt="Cap" width="88" height="44"></h3>
<p><strong>Easy · Linux</strong></p>
<br clear="all">

## 01. Reconnaissance

### 01.1 — Network & Port Scanning

La fase iniziale di ricognizione è stata condotta mediante Nmap, con l'obiettivo di identificare le porte TCP e UDP esposte dalla macchina target, i servizi attivi, le relative versioni e le informazioni disponibili sul sistema operativo.

**Target:** `10.129.226.96`  
**Tool:** Nmap 7.991

#### Command

```bash
nmap -sS -sU -T4 -A -v 10.129.226.96
```

| Option | Description |
| --- | --- |
| `-sS` | Scansione TCP SYN (half-open). |
| `-sU` | Scansione delle porte UDP. |
| `-T4` | Profilo temporale aggressivo per velocizzare la scansione. |
| `-A` | Abilita OS detection, version detection, script NSE predefiniti e traceroute. |
| `-v` | Incrementa il livello di dettaglio dell'output. |

Non essendo stato specificato un intervallo di porte, Nmap ha esaminato le 1000 porte più comuni per ciascun protocollo.

#### Scan Output

Estratto dell'output originale:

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

#### Scan Summary

<p align="center">
  <img src="images/recon-scan-summary.svg" alt="Nmap scan summary: TCP, UDP, duration and target" width="760">
</p>

#### Technical Analysis

La scansione ha confermato la raggiungibilità del target e identificato tre porte TCP aperte:

| Port | State | Service | Version |
| --- | --- | --- | --- |
| 21/tcp | Open | FTP | vsftpd 3.0.3 |
| 22/tcp | Open | SSH | OpenSSH 8.2p1 Ubuntu 4ubuntu0.2 |
| 80/tcp | Open | HTTP | Gunicorn |

- **FTP (21/tcp):** servizio di trasferimento file; la scansione non dimostra la possibilità di accesso anonimo o autenticato.
- **SSH (22/tcp):** servizio di accesso remoto. Il banner OpenSSH contiene un riferimento a Ubuntu, coerente con un target Linux.
- **HTTP (80/tcp):** server Gunicorn, con titolo della pagina **Security Dashboard**. Lo script NSE ha riportato i metodi HEAD, OPTIONS e GET. La presenza del servizio web costituisce un punto di interesse per la successiva enumerazione.

**UDP scan:** 985 porte chiuse e 15 classificate `open|filtered`. Tale stato non conferma la presenza di servizi attivi: Nmap non è riuscito a distinguere porte aperte da porte filtrate. Durante la scansione sono stati registrati pacchetti senza risposta, incrementi del ritardo di invio e il raggiungimento del limite di ritrasmissione per almeno una porta.

**OS detection:** il fingerprinting ha restituito possibili corrispondenze con Linux 5.x e MikroTik RouterOS 7.x. Si tratta di stime, non di un'identificazione certa della distribuzione o del kernel.

**Scan duration:** 1125.95 secondi (circa 18 minuti e 46 secondi), di cui 1001.72 secondi dedicati alla scansione UDP.

#### Attack Surface

<p align="center">
  <img src="images/recon-attack-surface.svg" alt="CAP attack surface: FTP 21/TCP, SSH 22/TCP, HTTP 80/TCP" width="760">
</p>

#### Conclusion

La ricognizione ha delineato la superficie di attacco iniziale del target: FTP, SSH e HTTP. I risultati costituiscono la base per la fase di Enumeration, senza dimostrare ancora la presenza di vulnerabilità sfruttabili.

### 01.2 — Gunicorn Web Server Fingerprinting

#### Technology Overview

Gunicorn (Green Unicorn) è un server HTTP applicativo open source scritto in Python, progettato per ambienti UNIX/Linux. Consente di esporre applicazioni Python attraverso HTTP, separando la gestione delle connessioni dalla logica applicativa.

| Parameter | Description |
| --- | --- |
| Software | Gunicorn — Green Unicorn |
| Type | HTTP Application Server |
| Language | Python |
| Interface | WSGI (architettura tradizionale) |
| Process model | Pre-fork workers |
| Common frameworks | Flask, Django, Bottle, Pyramid |
| Official website | [gunicorn.org](https://gunicorn.org/) |

Gunicorn non è un framework web: Flask e Django, per esempio, definiscono routing, logica applicativa e gestione delle risorse, mentre il server applicativo gestisce lo scambio HTTP con i client. Il riconoscimento di Gunicorn suggerisce uno stack Python, ma non identifica il framework utilizzato.

#### WSGI — Web Server Gateway Interface

WSGI è l'interfaccia software standardizzata dalla [PEP 3333](https://peps.python.org/pep-3333/) tra server e applicazione Python. Non è un protocollo di rete: il server interpreta la richiesta HTTP, prepara l'ambiente WSGI e invoca l'applicazione; quest'ultima restituisce stato, intestazioni e corpo della risposta tramite l'interfaccia prevista dalla specifica.

<p align="center">
  <img src="images/recon-gunicorn-wsgi.svg" alt="Typical Gunicorn deployment architecture" width="760">
</p>

*Fig. — Architettura WSGI tipica. L'eventuale reverse proxy e il framework non sono stati identificati sul target.*

#### Pre-fork Worker Architecture

Gunicorn adotta un modello a processi pre-fork. Il processo master (arbiter) supervisiona i worker, gestendone il ciclo di vita e il riavvio. I worker accettano le connessioni sul socket di ascolto condiviso ed elaborano direttamente le richieste; il master non agisce come intermediario HTTP per ogni connessione.

<p align="center">
  <img src="images/recon-gunicorn-workers.svg" alt="Gunicorn master and workers with shared listening socket" width="760">
</p>

| Worker model | Characteristics |
| --- | --- |
| Sync | Una richiesta alla volta per processo worker; modello predefinito tradizionale. |
| Gthread | Thread multipli per worker, utili per la concorrenza I/O. |
| Async | Worker asincroni, ad esempio Gevent, per gestire connessioni concorrenti e operazioni I/O. |

Il numero e la tipologia dei worker di CAP non sono determinabili dal risultato Nmap.

#### Fingerprinting Evidence — CAP

```text
80/tcp    open          http            Gunicorn
| http-methods:
|_  Supported Methods: HEAD OPTIONS GET
|_http-server-header: gunicorn
|_http-title: Security Dashboard
```

| Evidence | Interpretation |
| --- | --- |
| 80/tcp open | Servizio HTTP raggiungibile sulla porta 80. |
| Server: gunicorn | Indizio di un server applicativo Python; il banner non identifica la versione. |
| Security Dashboard | Titolo della risorsa web individuata, non prova della sua funzione effettiva. |
| HEAD | Richiesta dei metadati della risorsa senza il corpo della risposta. |
| OPTIONS | Richiesta di informazioni sulle opzioni di comunicazione HTTP. |
| GET | Recupero di una rappresentazione della risorsa. |

I metodi riportati da Nmap si riferiscono alla risorsa analizzata e non costituiscono un inventario completo dei metodi ammessi su tutti gli endpoint.

#### Security Considerations

Occorre distinguere la sicurezza del server Gunicorn dalla sicurezza dell'applicazione che esso ospita e della sua configurazione:

- **Server software:** versione, aggiornamenti e corretta interpretazione del protocollo HTTP.
- **Deployment:** eventuale reverse proxy, gestione delle connessioni, configurazione delle intestazioni inoltrate e privilegi del processo.
- **Application layer:** autenticazione, autorizzazione, accesso alle risorse e validazione degli input. Sono aspetti da verificare, non vulnerabilità già osservate.

La documentazione ufficiale raccomanda un reverse proxy per le installazioni di produzione, in particolare con worker sincroni, e la corretta delimitazione delle sorgenti fidate delle intestazioni inoltrate.

A titolo di ricerca documentale, gli advisory pubblici [CVE-2024-1135](https://github.com/advisories/GHSA-w3h3-4rj7-4ph4) e [CVE-2024-6827](https://nvd.nist.gov/vuln/detail/CVE-2024-6827) descrivono problemi di interpretazione delle richieste HTTP (request smuggling) in specifiche versioni di Gunicorn. Non essendo nota la versione installata su CAP né la configurazione del servizio, tali segnalazioni non possono essere attribuite al target. Nessun test di vulnerabilità è stato eseguito in questa fase.

#### Reconnaissance Assessment

La presenza di Gunicorn orienta l'analisi verso un'applicazione web verosimilmente Python. La prossima fase dovrà documentare il comportamento effettivo della Security Dashboard. Restano non verificati framework, versione del server, reverse proxy, configurazione interna e vulnerabilità applicative.

**Technical references:** [Gunicorn — Design](https://gunicorn.org/design/) · [Gunicorn — Deployment](https://gunicorn.org/deploy/) · [Gunicorn — Settings](https://gunicorn.org/reference/settings/) · [Python — PEP 3333](https://peps.python.org/pep-3333/).

## 02. Enumeration

## 03. Vulnerability Assessment

## 04. Exploitation

## 05. Initial Foothold

## 06. User Flag

## 07. Privilege Escalation

## 08. Root Flag

## 09. Attack Chain

## 10. Mitigation & Remediation

## 11. Lessons Learned

## 12. Tools & References
