# Diagnóstico

<!-- Preencha cada seção abaixo. Não renomeie nem remova os títulos: a correção é automática
     e procura exatamente estes títulos. Comentários como este são ignorados. -->

## Agente e modelo
<!-- Qual agente de código e qual modelo você usou. -->

Claude Code, com o modelo Claude Opus 5.6 (`claude-opus-5-6`).

## Trecho do log entregue ao agente
<!-- Cole o trecho do log do GitHub Actions que você passou para o agente. -->

```text
Run pytest
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/runner/work/Atividade-9-devops/Atividade-9-devops
configfile: pyproject.toml
testpaths: tests
collected 7 items

tests/test_descontos.py ....                                             [ 57%]
tests/test_relatorio.py .F.                                              [100%]

=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
E         
E         Left contains 1 more item:
E         {'2026-03-02': 4990}
E         Right contains 1 more item:
E         {'2026-03-01': 4990}
E         
E         Full diff: (-: missing in left side, +: extra in left side)
E           {
E         -     '2026-03-01': 4990,
E         ?               ^
E         +     '2026-03-02': 4990,
E         ?               ^
E           }

tests/test_relatorio.py:22: AssertionError
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
  
  Left contains 1 more item:
  {'2026-03-02': 4990}
  Right contains 1 more item:
  {'2026-03-01': 4990}
  
  Full diff: (-: missing in left side, +: extra in left side)
    {
  -     '2026-03-01': 4990,
  ?               ^
  +     '2026-03-02': 4990,
  ?               ^
    }
========================= 1 failed, 6 passed in 0.03s ==========================
Error: Process completed with exit code 1.
```

## Causa apontada pelo agente
<!-- Com suas palavras: qual foi a causa que o agente apontou para a falha. -->

O Agente informou, que a causa da falha no actions foi o codigo de relatorio.py não receber um fuso horário, logo quem "define" o fuso é a maquina que esta rodando os teste. No meu notebook passava pois esta no mesmo fuso de campina grande (loja online) o do github rodava em outro fuso e por esse motivo um teste falhava, pois no github um pedido ia para o dia seguinte.

```text
    {
  -     '2026-03-01': 4990,
  ?               ^
  +     '2026-03-02': 4990,
  ?               ^
    }
```

## A causa estava certa?
<!-- Sim ou não, e como você verificou. -->

Sim. Verifiquei de duas formas:

1. Vendo a tabela abaixo, com os testes que o agente executou em cinco fusos. "Código atual" é o código
   antes da correção: em UTC ele tem a mesma falha do CI, e no fuso da loja passa. Com o código
   corrigido, os 7 testes passam em todos os fusos.
2. Fazendo o push da correção e vendo na aba Actions que os testes passaram. O run
   [51138673683](https://github.com/fabioviniciusfs1/Atividade-9-devops/actions/runs/51138673683)
   ficou verde nos três jobs.

![Resultado dos testes em cinco fusos, antes e depois da correção](Captura%20de%20tela%20de%202026-12-22%2016-45-39.png)

## Correção aplicada
<!-- O que foi alterado. Se o agente sugeriu alguma correção que você recusou, conte aqui. -->

No commit `6c9ecd1`, `data_do_pedido` passou a converter o instante com o fuso da loja,
`ZoneInfo("America/Fortaleza")`, que cobre a Paraíba. O `tzdata` entrou no `requirements.txt` para a
correção funcionar também em sistemas sem base de fusos própria, como o Windows.

Não recusei nenhuma sugestão. O próprio agente descartou definir `TZ` no workflow ou no `Dockerfile`,
porque isso só esconderia o erro.

Fiz estas perguntas ao agente para entender e aprovar a correção:

- O que acrescentar o `tzdata` muda em sistemas com Linux, macOS e Windows?
- Qual a diferença entre `zoneinfo` e `tzdata`?
- Por que `FUSO_DA_LOJA = ZoneInfo("America/Fortaleza")` está hardcoded e como isso funciona em outras
  zonas?
