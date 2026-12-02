---
name: banca
description: Chama a banca de agentes (hacker, usuário confuso, programador sênior, testador e chefe) para revisar o projeto atual e decidir se está pronto para subir, entregando um relatório final com tudo que precisa corrigir. Use quando o usuário digitar /banca ou pedir para chamar a banca.
argument-hint: "[pasta ou foco opcional]"
---

# Banca de agentes

Alvo: $ARGUMENTS (se vazio, o projeto inteiro da pasta atual).

## 1. Preparar
- Confira que a pasta atual é um projeto com código. Se estiver vazia, pare e peça ao usuário para abrir a pasta do projeto.
- Crie a pasta `banca-relatorios/` na raiz do projeto. Se ela já existir de uma rodada anterior, apague os `.md` antigos.

## 2. Chamar os quatro avaliadores ao mesmo tempo
Numa única mensagem, lance quatro chamadas da ferramenta Agent em paralelo, com `subagent_type`:
`hacker`, `usuario-confuso`, `programador-senior` e `testador`.

O prompt de cada um deve ter o caminho absoluto do projeto, o alvo acima e o arquivo onde ele vai escrever o relatório (`banca-relatorios/<nome-do-agente>.md`). Cada agente já conhece o próprio papel, então não repita as instruções deles.

## 3. Conferir
Quando os quatro terminarem, verifique se os quatro relatórios existem. Se algum agente falhou, anote qual foi e siga sem ele.

## 4. Chamar o chefe
Lance o agente `chefe` com o caminho de `banca-relatorios/` e avise qual relatório faltou, se faltou algum.

## 5. Entregar
- Mostre ao usuário o veredito (APROVADO ou REPROVADO), a contagem de P0/P1/P2 e os três itens mais urgentes.
- Entregue o arquivo `banca-relatorios/RELATORIO-FINAL.md` (envie o arquivo, se houver ferramenta para isso, ou dê o link).
- Não corrija nada por conta própria. Pergunte se o usuário quer começar pelos itens P0.
