# AFR SGQ — Sistema de Gestão da Qualidade (CME)

Camada vertical de qualidade/saúde sobre [`afr_ecm`](https://github.com/afonsorcarvalho/afr_ecm).
Domínio CME / RDC 15 / ISO 13485.

## Funcionalidades

- **Não-Conformidade (NC)** + SLA 24h de disposição
- **CAPA** (Ação Corretiva/Preventiva) com verificação 30/60/90 dias
- **Recall** (recuperação de lote) com trigger em `dms.file`
- **NOTIVISA** — tecnovigilância (evento adverso / queixa técnica)
- **Renovação de licenças** — alertas de vencimento
- **Sumário de ciclos** de esterilização a partir de `dms.file`

## Instalação

Requer `afr_ecm` instalado. `depends=['afr_ecm']`.

## Repositório

Submódulo git do monorepo privado `odoo_engenapp`. Branch `main`.
