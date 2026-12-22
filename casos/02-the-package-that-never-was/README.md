# Caso 2: The Package That Never Was

**Alerta:** Inbound Email Containing Suspicious External Link
**Veredito:** Verdadeiro positivo · **Escalado:** Não  
**MITRE ATT&CK:** [T1566.002 (Phishing: Spearphishing Link)](https://attack.mitre.org/techniques/T1566/002/)

[← Voltar para os casos](../../README.md)

## Resumo

Um e-mail se passando por um aviso de entrega da Amazon pedia que a destinatária "confirmasse os dados de entrega" por um link encurtado do bit.ly, sob a ameaça de devolver o pacote em 48 horas.

## Investigação

- **Análise do e-mail:** o remetente `urgents@amazon[.]biz` não é um domínio da Amazon. A saudação é genérica ("Dear Customer"), o link é encurtado e esconde o destino real, e o texto cria urgência. O objetivo era coletar dados pessoais.
- **Busca no SIEM pela URL `bit[.]ly/3sHkX3da12340`:** 2 eventos. O e-mail recebido por `h.harris@thetrydaily.thm` às 18:59:49 e, às 19:01:03, uma conexão de `10.20.2.17` para `67.199.248.11:80` **bloqueada** pelo firewall (regra "Blocked Websites").
- **Identificação da usuária:** pela documentação da empresa, o IP `10.20.2.17` é o host `win-3457`, de Hannah Harris (RH). Ou seja, **ela clicou no link**.
- **Alcance:** nenhum outro funcionário recebeu e-mail de `urgents@amazon[.]biz`.
- **Reputação:** a URL foi classificada como **MALICIOUS**.

**Conclusão:** é phishing (verdadeiro positivo), mas o clique foi bloqueado e a página nunca carregou. Por isso, não escalei.

> Este caso e o [Caso 3](../03-block-at-the-door/) são o **mesmo incidente** visto por duas fontes diferentes: o gateway de e-mail e o firewall.

## Incident Report

**Time of Activity:**
From 12/18/2026 18:59:49 to 12/18/2026 19:01:03

**List of Affected Entities:**
- User: Hannah Harris (Human Resources)
- Source IP: 10.20.2.17
- Destination IP: 67.199.248.11
- Email from: `urgents@amazon[.]biz`, subject: "Your Amazon Package Couldn't Be Delivered – Action Required"

**Reason for Classifying as True Positive:**
The email pretends to be an Amazon delivery notice. The sender's domain is not Amazon's, the greeting is generic, the link is shortened, and the email pressures the recipient to act within 48 hours. It asks the recipient to confirm their shipping information through the link, so the attacker is after their personal details. The user clicked the link, but the firewall blocked the connection.

**Reason for Escalating the Alert:**
No escalation needed. No other employee received an email from `urgents@amazon[.]biz`.

**Recommended Remediation Actions:**
None.

**List of Attack Indicators:**

| Type | Value |
|------|-------|
| URL | `bit[.]ly/3sHkX3da12340` |
| Sender | `urgents@amazon[.]biz` |
| Destination IP | `67.199.248.11` |
| Source IP | `10.20.2.17` |

## Evidências

**Alerta**
![Alerta](evidencias/alerta.png)

**Splunk: busca pela URL** (e-mail recebido e conexão bloqueada no firewall)
![Splunk](evidencias/splunk.png)

**Documentação da empresa: IP 10.20.2.17 pertence a Hannah Harris**
![Documentação](evidencias/documentacao.png)

**Reputação da URL: MALICIOUS**
![Análise de URL](evidencias/analise-ip-url.png)
