# Investigações de Phishing | Analista SOC N1

Este repositório reúne **4 alertas de phishing que eu investiguei e documentei** no simulador de SOC do [TryHackMe](https://tryhackme.com). Em cada caso, fiz a triagem do alerta, investiguei no SIEM (Splunk), verifiquei a reputação de URLs e IPs, classifiquei o alerta como verdadeiro ou falso positivo, decidi se era preciso escalar e escrevi o relatório de incidente.

> ⚠️ Ambiente simulado. Empresa, pessoas, e-mails, domínios e IPs são fictícios e fazem parte do laboratório.

## Casos

| # | Alerta | Veredito | Escalado? | Resumo |
|---|--------|----------|-------------|--------|
| 1 | [The First Alert](casos/01-the-first-alert/) | Falso positivo | Não | E-mail de onboarding de um parceiro de RH legítimo, confirmado por um e-mail interno. |
| 2 | [The Package That Never Was](casos/02-the-package-that-never-was/) | Verdadeiro positivo | Não | Falso aviso de entrega da Amazon. A usuária clicou, mas o firewall bloqueou a conexão. |
| 3 | [Block at the Door](casos/03-block-at-the-door/) | Verdadeiro positivo | Não | Alerta do firewall correlacionado ao caso 2: mesmo clique, mesma máquina, conexão bloqueada. |
| 4 | [The Fake Sign-In Page](casos/04-the-fake-sign-in-page/) | Verdadeiro positivo | **Sim** | Página de login falsa da Microsoft com domínio parecido. A conexão foi permitida, com risco de roubo de credencial. |

> **Sobre as datas:** os prints dos alertas mostram o dia em que o simulador gerou cada alerta (21/12). Os relatórios usam o horário dos eventos registrados no SIEM (18/12).
>
> **Sobre os indicadores:** links e domínios maliciosos estão "desarmados" no texto (`hxxp`, `[.]`) para evitar cliques acidentais.

## Como eu fiz a triagem

1. **Ler o alerta:** remetente, destinatário, assunto, links e tipo de alerta.
2. **Analisar o e-mail:** domínio do remetente (falsificação, letras trocadas), tom de urgência, saudação genérica, links encurtados.
3. **Buscar no SIEM (Splunk):** procurar o domínio e a URL para descobrir quem recebeu e quem clicou, e se a conexão foi permitida ou bloqueada no firewall.
4. **Verificar a reputação:** analisar a URL e o IP de destino em uma ferramenta de threat intelligence.
5. **Identificar o usuário afetado:** relacionar o IP de origem ao usuário e ao host pela documentação da empresa.
6. **Classificar e decidir:** verdadeiro ou falso positivo, se é preciso escalar e quais ações de remediação recomendar.
7. **Documentar:** relatório com horário da atividade, entidades afetadas, justificativa e indicadores de ataque (IOCs).

## Ferramentas e conceitos

- **SIEM:** Splunk (busca em logs de e-mail e de firewall)
- **Threat intelligence:** análise de reputação de URL e IP
- **Fontes de log:** gateway de e-mail, firewall/proxy
- **Conceitos:** MITRE ATT&CK, triagem de alertas, classificação TP/FP, correlação de alertas, escalonamento para N2, IOCs, typosquatting, encurtadores de URL

## Estrutura

```
casos/
├── 01-the-first-alert/
├── 02-the-package-that-never-was/
├── 03-block-at-the-door/
└── 04-the-fake-sign-in-page/
    ├── README.md      # resumo em português + relatório de incidente (em inglês)
    └── evidencias/    # capturas de tela do alerta, do SIEM e da análise de reputação
```

Os relatórios de incidente estão em inglês, como costumam ser escritos no dia a dia de um SOC.
