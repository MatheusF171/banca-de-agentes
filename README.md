# Banda de Agentes 🎸

Cinco agentes do [Claude Code](https://claude.com/claude-code) que revisam o seu projeto antes de subir. Quatro deles atacam o código ao mesmo tempo, cada um de um jeito, e o chefe lê tudo e dá o veredito: **APROVADO** ou **REPROVADO**, com um documento do que precisa corrigir.

| Agente | Papel |
|---|---|
| 🔴 `hacker` | Tenta invadir o código: injeção, XSS, rotas sem login, segredos expostos, dependências vulneráveis. Mostra como explorar e a causa de cada falha. |
| 🟡 `usuario-confuso` | Usa o programa do jeito mais errado possível (campo vazio, emoji, `<script>`, clique duplo, voltar no navegador) até algo quebrar. |
| 🔵 `programador-senior` | Aponta código repetido, nomes que ninguém entende, funções gigantes, código morto. Sugere nomes melhores e dá nota ao código. |
| 🟢 `testador` | Roda a suíte de testes, o build e o lint, executa cada caso de uso e mostra uma tabela PASSOU/FALHOU com evidência. |
| 🟣 `chefe` | Lê os quatro relatórios, junta duplicados, confere os itens graves e escreve o relatório final com a lista de correções. |

## Instalação

Clone o repositório e copie os arquivos para a sua pasta de configuração do Claude Code (assim valem para todos os projetos).

**Windows (PowerShell)**
```powershell
git clone https://github.com/MatheusF171/banda-de-agentes.git
New-Item -ItemType Directory -Force "$HOME\.claude\agents", "$HOME\.claude\skills" | Out-Null
Copy-Item banda-de-agentes\agents\*.md "$HOME\.claude\agents\" -Force
Copy-Item banda-de-agentes\skills\banda "$HOME\.claude\skills\" -Recurse -Force
```

**macOS / Linux**
```bash
git clone https://github.com/MatheusF171/banda-de-agentes.git
mkdir -p ~/.claude/agents ~/.claude/skills
cp banda-de-agentes/agents/*.md ~/.claude/agents/
cp -r banda-de-agentes/skills/banda ~/.claude/skills/
```

Depois abra uma sessão nova do Claude Code.

## Uso

Na pasta do projeto:

```
/banda
```

Você também pode dar um foco: `/banda src/api` ou `/banda só o login`.

1. Hacker, usuário confuso, programador sênior e testador trabalham em paralelo e escrevem seus relatórios em `banda-relatorios/`.
2. O chefe lê os quatro e escreve `banda-relatorios/RELATORIO-FINAL.md`, com o veredito, um placar e uma lista de correções em P0 (bloqueia a subida), P1 e P2, cada uma com arquivo, linha e como corrigir.
3. Nada é corrigido sozinho: o Claude pergunta se você quer começar pelos P0.

**Reprova quando há:** falha de segurança crítica ou alta, perda de dados, app que cai, build quebrado ou fluxo principal falhando nos testes.

## Observações

- Coloque `banda-relatorios/` no seu `.gitignore` para não versionar os relatórios.
- Rodar a banda gasta bastante (5 agentes lendo o projeto inteiro). Use antes de subir, não a cada mudança.
- O hacker só ataca o código local e localhost, e mascara qualquer segredo que encontrar no relatório.
