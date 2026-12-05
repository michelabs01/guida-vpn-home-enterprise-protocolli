# 🛡️ Guida Completa alle VPN: Dal Funzionamento Base agli Scenari Home ed Enterprise Contemporanei

**Perché leggere questa guida?** Oggi si sente parlare di VPN ovunque — dalle pubblicità su Internet fino agli uffici aziendali in Smart Working — ma spesso con molta confusione. Questa guida spiega **in modo semplice, intuitivo e senza gergo inutile** cos'è davvero una VPN, come funziona dietro le quinte, quando serve a casa e come la usano le aziende moderne.

![Infografica VPN Home vs Enterprise](assets/vpn-home-enterprise-infografica.png)


---

## 1. Cos'è una VPN? (La Metafora Visiva per Tutti)

**VPN** significa *Virtual Private Network* (Rete Privata Virtuale).

Per capire come funziona senza essere un tecnico, immagina di dover spedire una lettera riservata:
* **Senza VPN (Internet normale):** è come spedire una **cartolina illustrata**. Chiunque la maneggi lungo il percorso (il gestore del Wi-Fi del bar, il tuo provider Internet, un malintenzionato sulla stessa rete) può leggere cosa c'è scritto e vedere chi sei e dove stai mandando i dati.
* **Con una VPN:** è come mettere la lettera dentro un **furgone blindato** che viaggia attraverso un **tunnel sotterraneo privato e crittografato** fino a destinazione. Dall'esterno si vede solo il furgone entrare nel tunnel, ma nessuno può vedere cosa c'è dentro né dove stia andando realmente.

### Schema Visivo: Traffico Normale vs Tunnel VPN

```mermaid
flowchart LR
    subgraph SENZA_VPN [❌ Connessione Standard - Esposta]
        U1[💻 Tuo Dispositivo] -- "Dati in chiaro / IP visibile" --> W1[📡 Wi-Fi Pubblico / ISP]
        W1 -- "Traffico intercettato o tracciato" --> S1[🌐 Sito Web / Server]
    end

    subgraph CON_VPN [✅ Connessione VPN - Protetta]
        U2[💻 Tuo Dispositivo] == "🔒 Tunnel Crittografato" ==> V2[🛡️ Server VPN]
        V2 -- "Esce con l'IP del Server VPN" --> S2[🌐 Sito Web / Rete Aziendale]
    end
```

---

## 2. Come Funziona in 3 Passaggi Semplici

Quando premi il tasto **"Connetti"** sulla tua app VPN, succedono tre cose in meno di un secondo:

1. **Autenticazione (Chi sei?):** il tuo dispositivo e il server VPN si riconoscono scambiandosi chiavi crittografiche (o certificati/password).
2. **Incapsulamento e Cifratura (La chiusura nel furgone):** ogni pacchetto di dati che esce dal tuo computer o smartphone viene cifrato (reso illeggibile) e inserito dentro un nuovo pacchetto diretto al server VPN.
3. **Instradamento (Uscita dal tunnel):** il server VPN riceve il pacchetto, lo decifra e lo inoltra al sito web o alla rete aziendale per conto tuo. Per il sito di destinazione, la richiesta arriva dal server VPN, non da casa tua.

---

## 3. I Protocolli VPN Principali (In Parole Semplici)

Il **protocollo** è l'insieme di regole matematiche che costruisce il tunnel e cifra i dati. Ecco i tre più importanti oggi:

| Protocollo | Carattere | Velocità | Sicurezza | Dove si usa di più |
| :--- | :--- | :--- | :--- | :--- |
| **WireGuard** | Moderno, leggero (~4.000 righe di codice) | ⚡ **Altissima** | 🔒 **Eccellente** (crittografia moderna) | Smartphone, uso quotidiano, reti moderne e self-hosted |
| **OpenVPN** | Il veterano open-source, super collaudato | ⚖️ **Media** | 🔒 **Molto Alta** (altamente configurabile) | Server aziendali, router, aggiramento firewall restrittivi |
| **IPsec / IKEv2** | Lo standard industriale integrato nei sistemi | 🚀 **Alta** (ottimo su mobile) | 🔒 **Alta** (se ben configurato) | Collegamenti tra sedi aziendali (*Site-to-Site*) e dispositivi mobili |

---

## 4. Casi Reali in Ambiente Home (Vita Quotidiana)

* **Wi-Fi Pubblici (Aeroporti, Hotel, Bar):** protegge l'home banking e le email da intercettazioni (*Man-in-the-Middle*) su reti aperte.
* **Accesso Remoto a Casa (Self-Hosted):** permette di raggiungere telecamere, NAS o domotica (*Home Assistant*) da fuori casa tramite WireGuard su Raspberry Pi/router, evitando di aprire porte pericolose su Internet (*Port Forwarding*).
* **Privacy dall'ISP e Geoblocking:** nasconde la cronologia dei siti visitati al provider Internet e permette di accedere a servizi del proprio paese quando si è all'estero.

---

## 5. Casi Reali in Ambiente Enterprise Contemporaneo

* **Remote Access VPN (Smart Working):** i dipendenti si collegano da remoto con **MFA** per accedere a gestionali ERP e database aziendali non esposti su Internet.
* **Site-to-Site VPN (Sedi e Cloud):** collega in modo permanente (24/7) i firewall di più sedi aziendali e i server Cloud (AWS / Azure) tramite tunnel **IPsec**.
* **Evoluzione verso ZTNA (Zero Trust Network Access):** a differenza delle vecchie VPN che danno accesso all'intera rete interna (rischio *Lateral Movement* se un PC è infetto), lo **ZTNA** verifica continuamente identità e stato del dispositivo concedendo accesso **solo alla singola applicazione autorizzata**.

```mermaid
flowchart TB
    subgraph TRAD [🏢 VPN Tradizionale - Accesso alla Rete]
        D1[👤 Dipendente] == "Tunnel VPN" ==> FW[🛡️ Firewall Aziendale]
        FW --> R1[🗄️ Server HR]
        FW --> R2[💰 Server Contabilità]
    end

    subgraph ZTNA [🚀 Zero Trust Contemporaneo - Accesso all'App]
        D2[👤 Dipendente + Check Dispositivo] == "Policy Granulare" ==> BR[🔐 Broker Zero Trust]
        BR -. "Consentito" .-> A1[🗄️ Solo App HR]
        BR -.-x |"Bloccato"| A2[💰 Server Contabilità]
    end
```

---

## 6. Vantaggi vs Svantaggi (Sfatiamo i Falsi Miti)

| ✅ Cosa FA davvero una VPN (Vantaggi) | ❌ Cosa NON FA una VPN (Limiti e Svantaggi) |
| :--- | :--- |
| **Cifra il traffico** proteggendoti su Wi-Fi pubblici e reti non fidate. | **Non ti protegge da Phishing o Malware:** se scarichi un virus, la VPN lo trasporta cifrato fino al tuo PC. |
| **Maschera il tuo vero indirizzo IP** e la tua posizione ai siti visitati. | **Non ti rende anonimo al 100%:** se fai login su Google/Social o accetti i cookie, resti tracciabile. |
| **Permette l'accesso sicuro** a reti domestiche o aziendali private da remoto. | **Può ridurre leggermente la velocità** a causa della cifratura e della distanza del server. |
| **Aggira blocchi geografici** su servizi e contenuti esteri. | **Sposti la fiducia sul provider VPN:** evita VPN gratuite opache che potrebbero rivendere i tuoi dati. |

---

## 7. Panoramica dei Tools: Open-Source vs Commerciali

### 🟢 Tools Open-Source e Self-Hosted (Trasparenza e Controllo)
* **WireGuard:** il punto di riferimento moderno per velocità e semplicità, integrato nel kernel Linux.
* **OpenVPN:** lo standard open-source storico, supportato da qualsiasi router, firewall e OS.
* **PiVPN:** installer guidato per configurare WireGuard o OpenVPN su Raspberry Pi o Ubuntu in 5 minuti.
* **Headscale:** server di coordinamento open-source self-hosted per reti mesh stile Tailscale.
* **pfSense / OPNsense:** firewall open-source per gestire VPN Site-to-Site e Remote Access in home-lab e PMI.

### 🔵 Tools Commerciali (Consumer & Enterprise)
* **Consumer (Privacy Quotidiana):** **Proton VPN** e **Mullvad VPN** (audit indipendenti, politica *no-log* reale e supporto WireGuard).
* **Enterprise & Zero Trust (Aziende):** **Cisco Secure Client (AnyConnect)**, **Palo Alto GlobalProtect** e **Fortinet FortiClient** (VPN aziendali classiche); **Tailscale** (mesh VPN su WireGuard); **Cloudflare Access** e **Zscaler Private Access** (piattaforme **ZTNA** contemporanee).
