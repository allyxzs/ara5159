# Curador de Jogos Mobile Casuais · ARA 5159

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5159/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5159/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Jogos Mobile Casuais logo">

**Curador de jogos mobile casuais com seleção comentada, critérios, rankings pessoais e recomendações locais.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Curador de jogos mobile casuais com seleção comentada, critérios, rankings pessoais e recomendações locais. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Classifique pela biblioteca que você realmente tem: jogos seus, minutos e notas neste aparelho vencem qualquer top dez global, e referências ficam breves.
- Jogo mobile casual cabe no ônibus: sessões de um polegar, offline primeiro e sequências que perdoam um dia perdido em vez de punir.
- Progresso é informação, não pressão: uma semana de jogo mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus saves, notas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:51590> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a classificar (sessões mobile casuais)** = `32.0`
- **Já classificados** = `8.0`
- **Classificados por semana** = `2.0`
- **Semanas de curadoria** = `7.0`

Saídas:

- **Falta classificar**: `24.0`
- **Necessário por semana**: `3.43`
- **Projeção de classificados**: `22.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5159 demo
Casual Mobile Games Curator
{"agent": "ara5159", "name": "Casual Mobile Games Curator", "inputs": [32.0, 8.0, 2.0, 7.0], "result": [24.0, 3.43, 22.0, 25.0]}
$ ./bin/ara5159 calculate 32.0 8.0 2.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5159","port":51590}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Sem apostas e sem dinheiro real: registros, rankings e recordes pessoais são só notas de jogo. Conteúdo de jogos protegidos só como referência breve; jogue e compartilhe só o que é seu ou licenciado para você. Jogo mobile casual cabe no ônibus: sessões de um polegar, offline primeiro e sequências que perdoam um dia perdido em vez de punir.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (51xx · Videogames, Mundos Digitais & Play).
