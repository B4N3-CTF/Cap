<img align="left" src="https://htb-mp-prod-public-storage.s3.eu-central-1.amazonaws.com/avatars/70ea3357a2d090af11a0953ec8717e90.png" alt="Hack The Box - Cap" width="140">

<h3><img src="images/cap-title.svg" alt="Cap" width="88" height="44"></h3>
<p><strong>Facile · Linux</strong></p>
<br clear="all">

## 01. Ricognizione

### 01.1 — Scansione della rete e delle porte

Abbiamo iniziato la ricognizione di CAP con Nmap 7.991 per individuare le porte aperte e i servizi esposti all'indirizzo `10.129.226.96`.

```bash
nmap -sS -sU -T4 -A -v 10.129.226.96
```

Con `-sS` e `-sU` abbiamo esaminato le 1000 porte TCP e le 1000 porte UDP più comuni. Il parametro `-T4` accelera la scansione, `-A` abilita il riconoscimento del sistema operativo e dei servizi, gli script NSE predefiniti e il traceroute, mentre `-v` aumenta il dettaglio dei risultati.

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

Sulla porta 21 troviamo vsftpd, mentre sulla 22 è attivo OpenSSH. La porta 80 espone Gunicorn e una pagina intitolata **Security Dashboard**, sulla quale concentriamo il nostro approfondimento.

Delle 1000 porte UDP, 985 risultano chiuse e 15 sono classificate come `open|filtered`: l'assenza di risposta non permette di distinguere una porta aperta da una filtrata.

Nmap ipotizza Linux 5.x o MikroTik RouterOS 7.x, senza identificare con certezza la versione del sistema operativo.

#### Superficie di attacco

<p align="center">
  <img src="images/recon-attack-surface.svg" alt="Superficie di attacco di CAP con FTP, SSH e HTTP" width="760">
</p>

### 01.2 — Identificazione del server web Gunicorn

#### Funzionamento di Gunicorn

Gunicorn (Green Unicorn) è un server HTTP applicativo open source scritto in Python per ambienti UNIX/Linux. Gestisce le richieste HTTP e le inoltra alle applicazioni sviluppate, ad esempio, con Flask o Django. La sua presenza suggerisce quindi l'utilizzo di Python, ma non identifica il framework impiegato su CAP.

#### WSGI — Interfaccia tra server web e applicazione

Gunicorn utilizza tradizionalmente WSGI, l'interfaccia definita dalla [PEP 3333](https://peps.python.org/pep-3333/) che collega il server all'applicazione Python. Il server interpreta la richiesta HTTP e invoca l'applicazione, che restituisce lo stato, le intestazioni e il corpo della risposta.

<p align="center">
  <img src="images/recon-gunicorn-wsgi.svg" alt="Architettura WSGI tipica di Gunicorn" width="760">
</p>

*Il diagramma rappresenta un'architettura tipica. Non abbiamo ancora verificato la presenza di un proxy inverso né identificato il framework della macchina CAP.*

#### Architettura a processi pre-fork

Gunicorn adotta un modello a processi pre-fork: un processo principale supervisiona i processi di lavoro (worker), che accettano le connessioni sul socket condiviso ed elaborano le richieste HTTP.

<p align="center">
  <img src="images/recon-gunicorn-workers.svg" alt="Processo principale e processi di lavoro di Gunicorn con socket condiviso" width="760">
</p>

La scansione non permette di identificare il numero o il tipo di processi configurati su CAP.

#### Evidenze raccolte su CAP

```text
80/tcp    open          http            Gunicorn
| http-methods:
|_  Supported Methods: HEAD OPTIONS GET
|_http-server-header: gunicorn
|_http-title: Security Dashboard
```

Nmap identifica Gunicorn, senza indicarne la versione, e rileva i metodi HEAD, OPTIONS e GET sulla risorsa esaminata. Questi risultati non descrivono necessariamente tutti i metodi disponibili nell'applicazione.

#### Considerazioni sulla sicurezza

La versione di Gunicorn e la configurazione del servizio non sono ancora note, quindi non possiamo attribuire al server vulnerabilità specifiche. L'analisi della Security Dashboard ci permetterà di valutare il funzionamento dell'applicazione e i suoi controlli di accesso.

Riferimenti alla documentazione di Gunicorn ([Architettura](https://gunicorn.org/design/), [Installazione in produzione](https://gunicorn.org/deploy/), [Configurazione](https://gunicorn.org/reference/settings/)) e alla specifica Python [PEP 3333](https://peps.python.org/pep-3333/).

### 01.3 — Ricerca delle vulnerabilità note (CVE)

Dopo aver identificato i servizi esposti, abbiamo confrontato le versioni riportate da Nmap con le vulnerabilità pubblicate nella [National Vulnerability Database (NVD)](https://nvd.nist.gov/vuln/search) e negli [avvisi di sicurezza Ubuntu](https://ubuntu.com/security/cves). Una CVE identifica una vulnerabilità nota, ma la corrispondenza con il nome di un servizio non dimostra che il sistema sia vulnerabile.

#### Metodo di ricerca

Nel database NVD possiamo cercare il nome del software e la versione, ad esempio `vsftpd 3.0.3` oppure `OpenSSH 8.2p1`. Per ogni risultato verifichiamo le versioni interessate, il componente coinvolto, le condizioni necessarie e l'eventuale correzione. Nel caso di OpenSSH confrontiamo anche la revisione Ubuntu, perché la distribuzione può integrare correzioni di sicurezza nelle versioni precedenti (backporting).

Come riscontro aggiuntivo possiamo consultare [Exploit Database](https://www.exploit-db.com/) attraverso SearchSploit, che ricerca nel catalogo locale senza eseguire gli exploit.

```bash
searchsploit vsftpd 3.0.3
searchsploit openssh 8.2
searchsploit gunicorn
```

Questi comandi sono esempi per riprodurre la ricerca, non operazioni già documentate sul terminale. L'assenza di risultati in SearchSploit non esclude la presenza di CVE.

#### FTP — vsftpd 3.0.3

La [CVE-2021-30047](https://ubuntu.com/security/CVE-2021-30047) riguarda la disponibilità del servizio (DoS), ma Ubuntu classifica i propri pacchetti come non interessati. Non costituisce quindi una prova di vulnerabilità su CAP.

Gli avvisi [CVE-2026-119567](https://access.redhat.com/security/cve/cve-2026-119567) e [CVE-2026-119568](https://www.suse.com/support/update/announcement/2026/suse-su-20265222-1/) riguardano rispettivamente l'elusione delle restrizioni sui comandi FTP da parte di utenti autenticati e la sicurezza del canale dati FTPS. Le segnalazioni comprendono versioni fino alla 3.0.5; non conosciamo però la revisione del pacchetto installato su CAP né la configurazione necessaria per stabilirne l'applicabilità.

#### SSH — OpenSSH 8.2p1-4ubuntu0.2

Il banner è coerente con il pacchetto OpenSSH di Ubuntu 20.04 LTS. Gli avvisi Canonical permettono di confrontare la revisione rilevata con quella in cui è stata introdotta ciascuna correzione.

| CVE | Correzione in Ubuntu 20.04 | Valutazione |
| --- | --- | --- |
| [CVE-2023-48795](https://ubuntu.com/security/notices/USN-6560-1) | 1:8.2p1-4ubuntu0.10 | Attacco Terrapin al protocollo SSH; richiede la possibilità di intercettare la comunicazione e condizioni crittografiche specifiche. |
| [CVE-2021-41617](https://ubuntu.com/security/CVE-2021-41617) | 1:8.2p1-4ubuntu0.11 | Elevazione dei privilegi con configurazioni non predefinite; Ubuntu segnala difficoltà di riproduzione sui propri pacchetti. |
| [CVE-2023-38408](https://ubuntu.com/security/notices/USN-6242-1) | 1:8.2p1-4ubuntu0.8 | Interessa ssh-agent e richiede condizioni specifiche di inoltro dell'agente; non equivale a una vulnerabilità diretta della porta 22. |
| [CVE-2021-28041](https://ubuntu.com/security/notices/USN-4762-1) | 1:8.2p1-4ubuntu0.2 | Già corretta nella revisione rilevata, se il pacchetto corrisponde al banner. |
| [CVE-2024-6387](https://ubuntu.com/security/CVE-2024-6387) | Non interessata | Ubuntu 20.04 non è interessato dalla regressione regreSSHion. |

#### HTTP — Gunicorn

La versione del server non è disponibile nell'output Nmap. Esistono segnalazioni relative a Gunicorn, come la [CVE-2024-6827](https://nvd.nist.gov/vuln/detail/CVE-2024-6827), riguardante l'interpretazione delle richieste HTTP. Senza conoscere la versione e la configurazione non possiamo attribuirla a CAP.

La ricerca documentale, effettuata il 29 novembre 2026, ha quindi individuato alcune CVE da valutare, ma non ha confermato alcuna vulnerabilità sfruttabile sul bersaglio. Il riepilogo è selettivo, non un inventario esaustivo delle CVE. Non sono stati eseguiti exploit o test di indisponibilità del servizio.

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
