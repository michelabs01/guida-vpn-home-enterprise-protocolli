# guida-vpn-home-enterprise-protocolli
Guida intuitiva alle VPN: cos'è, protocolli, casi reali in ambiente Home ed Enterprise contemporaneo, vantaggi/svantaggi e confronto tra tools Open-Source e Commerciali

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
