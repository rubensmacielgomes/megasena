# Mega-Sena — app gráfico

![Tela do app megasena com o resultado e os sete jogos](screenshot.png)

App desktop nativo do Omarchy que consulta o resultado da Mega-Sena na API da
Caixa e confere sete jogos editáveis. É a versão gráfica do script
`~/Documents/AREA_51/Loterias/megasena.py`.

## O que o app faz

- Consulta `https://servicebus2.caixa.gov.br/portaldeloterias/api/megasena`.
- Mostra concurso, data, dezenas sorteadas, rateios de 6, 5 e 4 acertos e o
  prêmio estimado para o próximo concurso.
- Compara cada uma das 7 apostas com as dezenas sorteadas e mostra quantos
  acertos houve e quais dezenas foram acertadas.
- Permite editar as dezenas dos 7 jogos, salvar em
  `~/.local/state/megasena/jogos.json` e restaurar os valores originais.
- Segue o tema do Omarchy (acento e arredondamento) e o idioma escolhido no
  Setup > Language.

## Como executar

```bash
cd ~/Work/megasena
./bin/build
./build/megasena
```

Para abrir pelo launcher, instale o pacote:

```bash
./bin/install
```

## Interface

| Elemento            | Função                                       |
| ------------------- | -------------------------------------------- |
| Consultar resultado | Busca o resultado e atualiza a conferência   |
| Salvar jogos        | Valida e grava as 7 apostas de forma atômica |
| Restaurar padrão    | Volta aos jogos originais (pede confirmação) |
| Dezenas sorteadas   | Bolas com o acento atual do tema             |
| Seus jogos          | Sete linhas editáveis com acertos por aposta |
| Ajuda               | Abre o overlay com os atalhos                |

## Atalhos

| Tecla                     | Ação                                  |
| ------------------------- | ------------------------------------- |
| `Espaço`                  | Consultar resultado                   |
| `Ctrl+S`                  | Salvar jogos                          |
| `?`                       | Mostrar/ocultar ajuda                 |
| `Q`                       | Sair (confirma alterações não salvas) |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Desfazer/refazer nos campos           |

## Arquitetura

| Arquivo                    | Papel                                 |
| -------------------------- | ------------------------------------- |
| `src/backend.{h,cpp}`      | Rede, JSON, acertos e persistência    |
| `src/theme.{h,cpp}`        | Acento e arredondamento via `hyprctl` |
| `src/translator.{h,cpp}`   | Idioma, plurais e formatação          |
| `src/Main.qml`             | Janela, layout, botões e atalhos      |
| `src/i18n/*.json`          | Catálogos `en`, `pt` e `pt-BR`        |
| `src/main.cpp`             | Entrada da GUI e da CLI               |
| `tests/megasena_tests.cpp` | Testes de backend, tema e tradução    |
| `pkgbuild/`                | PKGBUILD, `.desktop` e ícone          |

O C++ cuida de tudo que pode falhar (rede, arquivo, parsing) e expõe estados
como `Q_PROPERTY` e ações como `Q_INVOKABLE`. O QML só desenha a janela e
encaminha as interações.

## Comandos headless

Os comandos abaixo não abrem janela, imprimem JSON e saem com `0` em sucesso ou
`1` em erro (a mensagem vai para a saída de erro):

```bash
./build/megasena consultar --json
./build/megasena jogos --json
./build/megasena skill install
```

`consultar` traz o resultado e a conferência dos jogos salvos; `jogos` lista as
apostas atuais; `skill install` instala uma skill curta em
`~/.agents/skills/megasena/SKILL.md` para agentes usarem a CLI.

## Testes e build

```bash
./bin/build
./bin/test
```

Os testes cobrem normalização e validação das dezenas, contagem de acertos,
persistência, restauração, tema, arredondamento e traduções.

## Configuração

- **Jogos:** edite na janela e clique em *Salvar jogos*. O arquivo fica em
  `~/.local/state/megasena/jogos.json` e é gravado com `QSaveFile`.
- **Idioma:** o app lê `~/.config/omarchy/language` e reage a mudanças sem
  reiniciar. Sem Omarchy, usa inglês.
- **Tema:** o acento vem de
  `~/.local/state/omarchy/current/theme/colors.toml` (padrão `#FFD60A`).
- **Rede:** como no script original, erros de certificado do domínio da Caixa
  são ignorados para manter a consulta funcionando.
