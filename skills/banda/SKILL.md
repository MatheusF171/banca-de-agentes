---
name: banda
description: Chama a banda de agentes (hacker, usuário confuso, programador sênior, testador e chefe) para revisar o projeto atual e decidir se está pronto para subir, entregando um relatório final com tudo que precisa corrigir. Use quando o usuário digitar /banda ou pedir para chamar a banda.
argument-hint: "[pasta ou foco opcional]"
---

# Banda de agentes

Alvo: $ARGUMENTS (se vazio, o projeto inteiro da pasta atual).

## 1. Preparar
- Confira que a pasta atual é um projeto com código. Se estiver vazia, pare e peça ao usuário para abrir a pasta do projeto.
- Crie a pasta `banda-relatorios/` na raiz do projeto. Se já existir de uma rodada anterior, apague os `.md` antigos dela.

## 2. Chamar os quatro músicos, ao mesmo tempo
Numa única mensagem, lance quatro chamadas da ferramenta Agent em paralelo, com `subagent_type`:
`hacker`, `usuario-confuso`, `programador-senior` e `testador`.

O prompt de cada um deve conter: o caminho absoluto do projeto, o alvo acima e o arquivo onde ele deve escrever o relatório (`banda-relatorios/<nome-do-agente>.md`). Não repita as instruções deles: cada agente já sabe o seu papel.

## 3. Conferir
Quando os quatro terminarem, verifique se os quatro relatórios existem. Se algum agente falhou, anote qual e siga em frente sem ele.

## 4. Chamar o chefe
Lance o agente `chefe` com o caminho de `banda-relatorios/` e o aviso de qual relatório faltou, se faltou algum.

## 5. Entregar
- Mostre ao usuário o veredito (APROVADO ou REPROVADO), a contagem de P0/P1/P2 e os três itens mais urgentes.
- Entregue o arquivo `banda-relatorios/RELATORIO-FINAL.md` (envie o arquivo, se houver ferramenta para isso, ou dê o link).
- Não corrija nada por conta própria. Pergunte se o usuário quer que você comece pelos itens P0.
