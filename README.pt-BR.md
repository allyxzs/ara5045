# Planejador de Colorização Digital · ARA 5045

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5045/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5045/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Colorização Digital logo">

**Planejador local de colorização digital com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de colorização digital com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prazo vira número semanal: páginas ou cenas restantes divididas pelas semanas de estúdio. Ajuste o ritmo, nunca o descanso de mãos, olhos e costas.
- Colorize em passadas, não em pânico: cores chapadas primeiro, uma fonte de luz, sombras em camada própria e conferência em tons de cinza antes de exportar.
- Progresso é informação, não pressão: uma semana de desenho mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre suas páginas, cenas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:50450> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Páginas colorizadas planejadas** = `38.0`
- **Já feito** = `9.5`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `10.0`

Saídas:

- **Falta fazer**: `28.5`
- **Necessário por semana**: `2.85`
- **Projeção no prazo**: `19.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5045 demo
Digital Colouring Planner
{"agent": "ara5045", "name": "Digital Colouring Planner", "inputs": [38.0, 9.5, 1.0, 10.0], "result": [28.5, 2.85, 19.5, 25.0]}
$ ./bin/ara5045 calculate 38.0 9.5 1.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5045","port":50450}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e obras protegidas só em trechos curtos com crédito, sem redistribuir. Respeite direitos autorais: obras protegidas só em trechos curtos com crédito, sem redistribuir; desenhe e publique obra sua ou licenciada para você. Colorize em passadas, não em pânico: cores chapadas primeiro, uma fonte de luz, sombras em camada própria e conferência em tons de cinza antes de exportar.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (50xx · Animação, Quadrinhos & Ilustração).
