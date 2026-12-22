# Caso 4: The Fake Sign-In Page

**Alerta:** Inbound Email Containing Suspicious External Link
**Veredito:** Verdadeiro positivo · **Escalado:** **Sim**  
**MITRE ATT&CK:** [T1566.002 (Phishing: Spearphishing Link)](https://attack.mitre.org/techniques/T1566/002/)

[← Voltar para os casos](../../README.md)

## Resumo

Um e-mail se passando pela equipe de segurança da Microsoft avisava sobre um "login suspeito" e pedia que a destinatária clicasse em **Review Activity** para proteger a conta. O link levava a uma página de login falsa.

## Investigação

- **Análise do e-mail:** o domínio `m1crosoftsupport[.]co` troca a letra "i" pelo número "1" (typosquatting) e não é da Microsoft. O texto usa medo e urgência para levar ao clique.
- **Busca no SIEM pelo domínio:** os logs de firewall mostram que a máquina de Charlotte Allen (Web Development, `10.20.2.25`) se conectou a `45.148.10.131`, e **a conexão foi permitida**.
- **Reputação:** o IP de destino foi classificado como **MALICIOUS**.
- **Impacto:** os logs não mostram se a usuária digitou a senha na página falsa. Se digitou, a credencial está comprometida.

**Conclusão:** é um verdadeiro positivo com possível comprometimento de credencial. Escalei e recomendei a redefinição da senha e a revisão dos logins da conta.

## Incident Report

**Time of Activity:**
From 12/18/2026 19:02:07 to 12/18/2026 19:03:16

**List of Affected Entities:**
- User: Charlotte Allen (Web Development)
- Source IP: 10.20.2.25
- Destination IP: 45.148.10.131
- Email from: `no-reply@m1crosoftsupport[.]co`, subject: "Unusual Sign-In Activity on Your Microsoft Account"

**Reason for Classifying as True Positive:**
The email impersonates Microsoft from a lookalike domain that replaces the letter "i" with the number "1". It claims there was an unusual sign-in and urges the user to "Review Activity" through a link to a fake login page. Firewall logs show that the user's machine connected to the link, and the connection was allowed. TryDetectThis reports the destination IP as malicious.

**Reason for Escalating the Alert:**
Escalation is required. Charlotte's machine reached the fake login page, and the logs do not show whether she entered her password. If she did, the attacker now has it.

**Recommended Remediation Actions:**
Reset her password and review her account for any sign-ins she did not make.

**List of Attack Indicators:**

| Type | Value |
|------|-------|
| URL | `hxxps://m1crosoftsupport[.]co/login` |
| Sender | `no-reply@m1crosoftsupport[.]co` |
| Destination IP | `45.148.10.131` |
| Source IP | `10.20.2.25` |

## Evidências

**Alerta**
![Alerta](evidencias/alerta.png)

**Reputação do IP de destino: MALICIOUS**
![Análise de IP](evidencias/analise-ip-url.png)
