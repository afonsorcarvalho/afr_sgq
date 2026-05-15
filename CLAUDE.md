# CLAUDE.md — afr_sgq

## Repositório

Este diretório é um **git submodule** referenciado pelo monorepo
`odoo_engenapp` em `addons/afr_sgq/`.

| Item | Valor |
|---|---|
| Repo standalone | `https://github.com/afonsorcarvalho/afr_sgq.git` |
| Branch padrão | `main` |
| Path no monorepo | `addons/afr_sgq` |
| Criação (split de afr_ecm) | 2026-05-14 |

## Regras de Commit / Push (CRÍTICO)

**Commits e pushes deste módulo SEMPRE de dentro deste diretório.** Nunca
operar via path do monorepo (`addons/afr_sgq/...`).

```bash
cd /home/afonso/docker/odoo_engenapp/addons/afr_sgq
git add <paths-relativos-ao-módulo>
git commit -m "feat(afr_sgq): ..."
git push origin main
```

Após push, atualizar pointer no monorepo:
```bash
cd /home/afonso/docker/odoo_engenapp
git add addons/afr_sgq
git commit -m "chore: bump afr_sgq submodule"
git push
```

**Agentes (haiku):** invocar `git-commit-push` com `cwd` apontando pra
ESTE dir, não pro monorepo.

## Stack e contexto rápido

- Odoo 16.0
- `depends=['afr_ecm']` — camada vertical de qualidade/saúde sobre o ECM
  corporativo genérico
- Domínio: CME / RDC 15 / ISO 13485
- Workflows: Não-Conformidade (NC), CAPA, Recall, NOTIVISA
  (tecnovigilância), renovação de licenças, sumário de ciclos de
  esterilização
- 3 grupos de área próprios: `group_ecm_area_sgq`, `group_ecm_area_operacao`,
  `group_ecm_area_regulatorio` (categoria `afr_ecm.module_category_ecm_areas`)
- Models mantêm prefixo `afr.ecm.*` (`afr.ecm.nc` etc.) — naming histórico,
  não é acoplamento

## Convenções

- Bump version em `__manifest__.py` a cada feature/fix relevante
  (formato `16.0.X.Y.Z`)
- Audit log via mixin `afr.ecm.audit.mixin` (definido em afr_ecm)
- Zero seed de taxonomia — doc types e estrutura de pastas são dados runtime
