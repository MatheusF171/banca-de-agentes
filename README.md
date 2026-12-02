# Banca de agentes

Cinco agentes para o [Claude Code](https://claude.com/claude-code) que revisam um projeto antes de ele ir para o ar. Quatro trabalham ao mesmo tempo, cada um atrás de um tipo de problema. O quinto, o chefe, lê os relatórios, decide se o projeto está aprovado ou reprovado e entrega um documento com tudo que precisa ser corrigido.

| Agente | O que faz |
|---|---|
| `hacker` | Procura brechas de segurança: injeção, XSS, rotas sem login, segredos no código e dependências vulneráveis. Para cada falha, mostra como explorar e qual trecho a causa. |
| `usuario-confuso` | Usa o programa do jeito errado (campo vazio, texto gigante, `<script>`, clique duplo, voltar no navegador) até algo quebrar. |
| `programador-senior` | Aponta código repetido, nomes ruins, funções gigantes e código morto, sugere nomes melhores e dá uma nota ao código. |
| `testador` | Roda os testes, o build e o lint, executa cada caso de uso e monta uma tabela de PASSOU/FALHOU com a saída de cada um. |
| `chefe` | Lê os quatro relatórios, junta os problemas repetidos, confere no código os mais graves e escreve o relatório final. |

## Instalação

Clone o repositório e copie os arquivos para a pasta de configuração do Claude Code. Assim a banca fica disponível em qualquer projeto.

Windows (PowerShell):
```powershell
git clone https://github.com/MatheusF171/banca-de-agentes.git
New-Item -ItemType Directory -Force "$HOME\.claude\agents", "$HOME\.claude\skills" | Out-Null
Copy-Item banca-de-agentes\agents\*.md "$HOME\.claude\agents\" -Force
Copy-Item banca-de-agentes\skills\banca "$HOME\.claude\skills\" -Recurse -Force
```

macOS e Linux:
```bash
git clone https://github.com/MatheusF171/banca-de-agentes.git
mkdir -p ~/.claude/agents ~/.claude/skills
cp banca-de-agentes/agents/*.md ~/.claude/agents/
cp -r banca-de-agentes/skills/banca ~/.claude/skills/
```

Depois, abra uma sessão nova do Claude Code.

## Uso

Dentro da pasta do projeto, digite:

```
/banca
```

Para revisar só uma parte, passe um foco: `/banca src/api` ou `/banca só o login`.

Os quatro avaliadores escrevem seus relatórios em `banca-relatorios/`. Em seguida, o chefe lê tudo e cria `banca-relatorios/RELATORIO-FINAL.md` com o veredito, um placar por agente e a lista de correções por prioridade: P0 impede a subida, P1 deve ser corrigido logo depois e P2 fica para quando der. Cada item traz o arquivo, a linha e como corrigir. O Claude não mexe no código sozinho; ele pergunta antes de começar pelos P0.

O projeto é reprovado se houver falha de segurança crítica ou alta, perda de dados, app que cai, build quebrado ou fluxo principal falhando nos testes.

## Observações

- Coloque `banca-relatorios/` no `.gitignore` para não versionar os relatórios.
- Cada rodada consome bastante do seu limite de uso, porque são cinco agentes lendo o projeto inteiro. Rode antes de publicar, e não a cada mudança.
- O hacker só ataca o código local e o localhost, e esconde no relatório qualquer segredo que encontrar.
