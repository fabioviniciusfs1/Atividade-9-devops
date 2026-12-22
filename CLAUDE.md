# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é este repositório

Atividade prática de DevOps (enunciado completo em `ENUNCIADO.md`): colocar uma pequena loja em Python num pipeline de CI no GitHub Actions e diagnosticar as falhas a partir do log. A correção é automática, então nomes de arquivos, jobs e títulos importam.

## Comandos

```bash
python -m venv .venv && source .venv/bin/activate   # em fish: source .venv/bin/activate.fish
pip install -r requirements.txt
ruff check .
pytest
pytest tests/test_relatorio.py::test_dias_saem_em_ordem   # um único teste
TZ=UTC pytest                                             # suíte em outro fuso horário
python -m loja [caminho/para/pedidos.json]                # padrão: dados/pedidos.json
```

O pacote `loja` usa apenas a biblioteca padrão (Python >= 3.10). Em `requirements.txt`, `pytest` e `ruff` são ferramentas de desenvolvimento, e `tzdata` fornece a base de fusos do `zoneinfo` onde o sistema não tem uma (Windows, Linux mínimos). O `Dockerfile` não instala o `requirements.txt`.

## Domínio

- `criado_em` é um instante em segundos desde a época Unix, gravado pelo sistema de pagamentos.
- A loja opera no horário local de Campina Grande, e o financeiro fecha o caixa de cada dia por esse calendário.
- Valores monetários são inteiros em centavos; a conversão para reais só acontece na impressão, em `loja/__main__.py`.

## Regras da atividade

- Não altere, apague nem adicione nada em `tests/`.
- Não altere `loja/` antes do primeiro push do CI. O histórico da `main` precisa ter um run com falha no job `test` anterior ao primeiro run todo verde. Se notar um problema antes disso, avise o usuário em vez de corrigir.
- `.github/workflows/ci.yml` dispara em `push` e tem exatamente três jobs, `lint` (`ruff check .`), `test` (`pytest`) e `build` (constrói a imagem Docker), sem `name:` diferente nos jobs.
- O `Dockerfile` fica na raiz e roda `python -m loja`.
- Correções precisam funcionar em qualquer máquina e a suíte precisa passar em fusos horários diferentes. Mudar a configuração do ambiente (por exemplo, definir `TZ` no workflow) não conta como correção.
- Em `DIAGNOSTICO.md`, preencha todas as seções sem renomear nem remover os títulos.
- O último run da `main` precisa terminar verde nos três jobs.
