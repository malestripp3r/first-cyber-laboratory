# Détection réseau — Suricata, Kali Linux et Wazuh

## 1. Objectif

Mettre en place une chaîne de détection réseau de bout en bout : une reconnaissance TCP est effectuée depuis Kali Linux, inspectée par Suricata sur OPNsense, puis centralisée et enrichie dans Wazuh.

Ce scénario complète la supervision Windows et Active Directory par une source de télémétrie réseau. Tous les tests sont réalisés sur les machines du homelab.

**Statut : scénario 10 validé le 13 décembre 2026.**

## 2. Environnement

| Composant | Rôle | Adresse / interface |
|---|---|---|
| KALI01 (Kali Linux) | Machine de simulation Red Team | `10.10.50.10/24` |
| FW01 (OPNsense + Suricata) | Routage, filtrage et IDS | `em4` / ATTACK : `10.10.50.1/24` |
| DC01 (Windows Server 2025) | Contrôleur de domaine ciblé par le test | `10.10.20.10/24` |
| WAZUH01 (Ubuntu Server) | Manager et tableau de bord SIEM | `10.10.30.10/24` |

Le réseau interne VirtualBox `LAB-ATTACK` (`10.10.50.0/24`) est raccordé à une cinquième carte réseau d'OPNsense. Kali utilise `10.10.50.1` comme passerelle.

```text
KALI01 (10.10.50.10) -- LAB-ATTACK --> FW01 / Suricata (em4)
                                           |
                                           +--> DC01 (10.10.20.10)
                                           |
                                           +-- agent Wazuh --> WAZUH01 (10.10.30.10)
```

Une règle OPNsense sur l'interface ATTACK autorise les communications **TCP de KALI01 vers DC01** pour ce test ; le reste du trafic demeure soumis aux règles du pare-feu. La capture réseau s'effectue en mode IDS (sans blocage par Suricata).

## 3. Configuration de la détection

### Suricata sur OPNsense

- Capture mode : `PCAP live mode (IDS)`.
- Interfaces surveillées : `LAN` (`em1`) et `ATTACK` (`em4`).
- Source des signatures : Emerging Threats Open, ensemble `emerging-scan.rules`.
- Signature retenue : **SID `2009582` — `ET SCAN NMAP -sS window 1024`**, avec action `Alert`.

Les variables réseau ont été adaptées afin de distinguer les réseaux à protéger du réseau d'attaque :

```yaml
HOME_NET: "[10.10.10.0/24,10.10.20.0/24,10.10.30.0/24]"
EXTERNAL_NET: "!$HOME_NET"
```

Le sous-réseau Kali `10.10.50.0/24` est volontairement exclu de `HOME_NET`. Les signatures utilisant le sens `$EXTERNAL_NET -> $HOME_NET` peuvent ainsi correspondre au trafic de simulation.

Une règle temporaire OPNsense **`kali to dc01 detection`** a d'abord permis de valider la génération d'alertes Suricata. Elle a ensuite été **désactivée**, une fois la signature ET SCAN confirmée, afin d'éviter les alertes sur toute communication Kali → DC01.

### Agent Wazuh sur OPNsense

Le plugin `os-wazuh-agent` est installé et configuré pour transmettre les événements IDS au manager `10.10.30.10`, via TCP/1514.

| Paramètre | Valeur validée |
|---|---|
| Agent | `FW01-OPNsense` |
| ID Wazuh | `003` |
| Adresse de l'agent vue par Wazuh | `10.10.30.1` |
| Statut | `Active` |
| Collecte des événements IDS | Activée |
| Règle générique Wazuh pour les alertes Suricata | `86601` |

## 4. Simulation

Depuis KALI01, le scan SYN a été exécuté uniquement contre DC01 :

```bash
sudo nmap -n -sS -Pn -p 53,88,135,389,445 --reason 10.10.20.10
```

`-n` désactive la résolution DNS, `-sS` réalise un scan SYN, `-Pn` ignore la découverte d'hôte et `--reason` précise l'origine des états de ports. Les cinq ports ciblés ont répondu `open` avec `syn-ack` lors du test réussi.

Avant correction de la politique réseau, Nmap retournait `filtered` pour les mêmes ports. L'analyse de **Firewall → Log Files → Live View** montrait des paquets `10.10.50.10 -> 10.10.20.10` bloqués par `Default deny / state violation rule`. L'ajout d'une règle TCP limitée à KALI01 et DC01 sur l'interface ATTACK a permis le passage du trafic.

La capture suivante a confirmé la présence des paquets sur l'interface surveillée :

```sh
tcpdump -ni em4 'src host 10.10.50.10 and dst host 10.10.20.10 and tcp' -c 10
```

Les requêtes SYN ont été observées notamment vers les ports TCP 53, 88, 135, 389 et 445.

## 5. Règle SOC personnalisée dans Wazuh

Suricata génère une alerte `ET SCAN NMAP -sS window 1024` (SID `2009582`), initialement reconnue par la règle Wazuh `86601` (niveau 3). Une règle locale a été créée pour lui attribuer le **niveau 8** et la technique **MITRE ATT&CK T1046 — Network Service Discovery**.

Règle enregistrée dans `/var/ossec/etc/rules/local_rules.xml` sur WAZUH01 :

```xml
<group name="local,suricata,nmap,">
  <rule id="100150" level="8">
    <if_sid>86601</if_sid>
    <field name="alert.signature_id" type="pcre2">^2009582$</field>
    <description>SOC - Nmap SYN scan detected by Suricata: $(src_ip) -> $(dest_ip)</description>
    <mitre>
      <id>T1046</id>
    </mitre>
  </rule>
</group>
```

La syntaxe a été contrôlée, puis le manager redémarré :

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

Une copie de la règle est conservée dans [`rules/suricata-nmap.xml`](../rules/suricata-nmap.xml).

## 6. Résultats et investigation SOC

Le scan a produit une alerte Suricata puis une alerte **Wazuh `100150`, niveau 8**, visible dans **Threat Hunting**.

| Champ de l'événement | Valeur observée |
|---|---|
| `agent.name` | `FW01-OPNsense` |
| `data.src_ip` | `10.10.50.10` (KALI01) |
| `data.src_port` | `42129` (événement examiné) |
| `data.dest_ip` | `10.10.20.10` (DC01) |
| `data.dest_port` | `135` (événement examiné) |
| `data.proto` | `TCP` |
| `data.in_iface` | `em4` |
| `data.alert.signature` | `ET SCAN NMAP -sS window 1024` |
| `data.alert.signature_id` | `2009582` |
| `data.alert.category` | `Attempted Information Leak` |
| `data.alert.action` | `allowed` |
| `rule.id` | `100150` |
| `rule.level` | `8` |
| `rule.mitre.id` | `T1046` |
| `location` | `/var/log/suricata/eve.json` |

Le champ `allowed` signifie que l'IDS n'a pas bloqué ce paquet. La catégorie *Attempted Information Leak* appartient à la classification de la signature et **ne prouve pas une exfiltration**. L'activité correspond ici à une reconnaissance contrôlée, sans exploitation ni compromission démontrée.

**Preuves constatées durant le laboratoire :** paquets SYN visibles dans `tcpdump`, signatures ET SCAN dans Suricata, événements génériques `86601`, puis événement enrichi `100150` dans Wazuh avec ses champs source, destination, SID et MITRE.

## 7. Conclusion et limites

**Résultat : détection réseau et centralisation SIEM validées.** La chaîne KALI01 → OPNsense/Suricata → agent Wazuh → WAZUH01 fonctionne, et la règle personnalisée `100150` reconnaît la signature Nmap ciblée.

Cette signature dépend toutefois de caractéristiques particulières des paquets Nmap : elle ne détectera pas nécessairement tous les scans. Une détection plus générale pourrait combiner des signatures réseau, des seuils temporels et le contexte des actifs.

À améliorer : limiter les ports autorisés depuis ATTACK aux besoins des futurs scénarios, conserver les captures d'alerte dans le dépôt et construire des procédures de triage/réponse SOC.
