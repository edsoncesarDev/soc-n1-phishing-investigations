# Caso 3: Block at the Door

**Alerta:** Access to Blacklisted External URL Blocked by Firewall
**Veredito:** Verdadeiro positivo · **Escalado:** Não  
**MITRE ATT&CK:** [T1566.002 (Phishing: Spearphishing Link)](https://attack.mitre.org/techniques/T1566/002/)

[← Voltar para os casos](../../README.md)

## Resumo

O firewall bloqueou uma tentativa de acesso a uma URL que estava na lista de bloqueio. O alerta avisa que a lista só cobre ameaças conhecidas, então era preciso entender de onde veio o acesso.

## Investigação

- **Correlação:** a URL (`hxxp://bit[.]ly/3sHkX3da12340`), o IP de origem (`10.20.2.17`) e o IP de destino (`67.199.248.11`) são os mesmos do [Caso 2](../02-the-package-that-never-was/). O acesso foi o clique de Hannah Harris (RH) no link do falso aviso de entrega da Amazon enviado por `urgents@amazon[.]biz`.
- **Reputação:** o IP de destino foi classificado como **MALICIOUS**.
- **Resultado da conexão:** bloqueada pela regra "Blocked Websites", então o link nunca carregou.
- **Alcance:** nenhuma outra máquina se conectou ao link ou ao IP.

**Conclusão:** é um verdadeiro positivo, mas a ameaça foi contida pelo firewall, sem necessidade de escalar.

## Incident Report

**Time of Activity:**
12/18/2026 19:01:03

**List of Affected Entities:**
- User: Hannah Harris (Human Resources)
- Source IP: 10.20.2.17
- Destination IP: 67.199.248.11

**Reason for Classifying as True Positive:**
The user's machine tried to open a link from a phishing email pretending to be an Amazon delivery notice, sent from `urgents@amazon[.]biz`. TryDetectThis reports the destination IP as malicious. The firewall blocked the connection under the "Blocked Websites" rule, so the link never loaded. The link is a shortened bit.ly URL, which hides where it leads. No other machine connected to the link or its IP.

**Reason for Escalating the Alert:**
No escalation needed.

**Recommended Remediation Actions:**
None.

**List of Attack Indicators:**

| Type | Value |
|------|-------|
| URL | `hxxp://bit[.]ly/3sHkX3da12340` |
| Destination IP | `67.199.248.11` |
| Destination port | `80` |
| Source IP | `10.20.2.17` |

## Evidências

**Alerta do firewall**
![Alerta](evidencias/alerta.png)

**Reputação do IP de destino: MALICIOUS**
![Análise de IP](evidencias/analise-ip-url.png)
