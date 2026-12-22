# Caso 1: The First Alert

**Alerta:** Inbound Email Containing Suspicious External Link
**Veredito:** Falso positivo · **Escalado:** Não

[← Voltar para os casos](../../README.md)

## Resumo

O alerta disparou porque um e-mail externo de `onboarding@hrconnex.thm` pedia que a destinatária clicasse em um link para concluir o cadastro. À primeira vista, parecia phishing: remetente externo, pedido de ação e link para outro domínio.

## Investigação

- **Busca no SIEM por `hrconnex.thm`:** encontrei 3 eventos. Dois eram o mesmo e-mail de onboarding, enviado duas vezes para `j.garcia@thetrydaily.thm`. O terceiro era um e-mail **interno** de Hannah Harris (RH) para Jacob Carter (Suporte de TI), avisando que a nova funcionária J. Garcia não tinha recebido o e-mail de onboarding da `hrconnex.thm`, **o novo parceiro terceirizado de RH da empresa**.
- **Reputação da URL:** a análise do link de onboarding retornou **CLEAN**.
- **Logs de firewall:** nenhuma conexão com o link.

**Conclusão:** o e-mail era legítimo e esperado. Classifiquei como falso positivo, sem necessidade de ação.

## Incident Report

**Time of Activity:**
12/18/2026 19:00:58.284 (timestamp of the onboarding email in the SIEM)

**List of Related Entities:**
- Sender: `onboarding@hrconnex.thm`
- Recipient: `j.garcia@thetrydaily.thm`
- Link: `https://hrconnex.thm/onboarding/15400654060/j.garcia`

**Reason for Classifying as False Positive:**
The email asks the recipient to click an external link, but an internal email from Hannah Harris (Human Resources) to Jacob Carter (IT Support) confirms that hrconnex.thm is the company's new third-party HR partner and that J. Garcia was expecting this onboarding email. No firewall logs show any connection to the link. No further action is needed.

## Evidências

**Alerta**
![Alerta](evidencias/alerta.png)

**Splunk: busca por `hrconnex.thm`** (o e-mail interno que confirma o parceiro está destacado)
![Splunk](evidencias/splunk.png)

**Reputação da URL: CLEAN**
![Análise de URL](evidencias/analise-ip-url.png)
