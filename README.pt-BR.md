# Guia de Festas e Tradições do Bairro · ARA 6089

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6089/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6089/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Festas e Tradições do Bairro logo">

**Guia de blocos, procissões e tradições locais.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia de blocos, procissões e tradições locais. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Mapeie trajeto, concentração e dispersão separadamente; multidão precisa dos três planejados.
- Respeite a fé e o bairro por trás de cada procissão; você é visita naquela rua.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Captura de tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60890> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Blocos e procissões a mapear** = `30.0`
- **Já mapeados** = `12.0`
- **Mapeados por mês** = `2.0`
- **Meses de mapeamento** = `6.0`

Saídas:

- **Falta mapear**: `18.0`
- **Necessário por mês**: `3.0`
- **Projeção de mapeados**: `24.0`
- **Progresso até aqui (%)**: `40.0`

```console
$ ./bin/ara6089 demo
Neighborhood Festivals & Traditions Guide
{"agent": "ara6089", "name": "Neighborhood Festivals & Traditions Guide", "inputs": [30.0, 12.0, 2.0, 6.0], "result": [18.0, 3.0, 24.0, 40.0]}
$ ./bin/ara6089 calculate 30.0 12.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6089","port":60890}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só a `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os testes fixam os três nos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Respeite o patrimônio, as regras locais e as autorizações; em multidão ou emergência, siga as autoridades locais e ligue para os serviços de emergência. Respeite a fé e o bairro por trás de cada procissão; você é visita naquela rua.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
