<p align="center"><img src="assets/demo.gif" alt="ARA 1663 demo" width="720"></p>

<p align="center"><img src="assets/logo.svg" alt="ARA 1663 logo" width="120"></p>

# ARA 1663 — Caderno de Ciência Forense

**Cada etiqueta diz se a cadeia se manteve.**

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![CI](https://github.com/allyxzs/ara1663/actions/workflows/ci.yml/badge.svg)

## O que faz

Pontua o quão defensável uma evidência fictícia parece a partir de integridade, etapas documentadas da cadeia de custódia e risco de contaminação.

- **Índice de confiabilidade**
- **Etapas de custódia faltantes**
- **Completude da cadeia (%)**
- Trilingual interface EN (default) / PT / ES with saved preference
- CLI + local JSON API, deterministic offline demo, chart SVG from the code itself

## Interface

![ARA 1663](assets/print.png)

## Gráfico gerado pelo próprio código

![chart](assets/grafico.svg)

## Rodar localmente

Só biblioteca padrão, zero dependências. (Rust)

```bash
./bin/ara1663 demo
./bin/ara1663 analyze exemplo/input.json
./bin/ara1663 grafico assets/grafico.svg
./bin/ara1663 serve   # http://127.0.0.1:16630
make check
```

## Demo determinística (dados fictícios, 2026-12-18)

```json
{
  "agente": "ara1663",
  "input": {
    "integrity_percent": 92,
    "chain_steps_documented": 5,
    "contamination_risk_percent": 8
  },
  "metrics": [
    70.5333,
    1,
    83.3333
  ],
  "score": 70.5333,
  "verdict": "high"
}
```

## Entrada de exemplo

Veja [`exemplo/input.json`](exemplo/input.json) — dados fictícios e fixos, totalmente offline.

| Field | Meaning | Demo value |
|---|---|---|
| `integrity_percent` | Integridade da evidência (%) | 92 |
| `chain_steps_documented` | Etapas da cadeia de custódia documentadas (de 6) | 5 |
| `contamination_risk_percent` | Risco de contaminação (%) | 8 |

## API local

| Method | Route | Description |
|---|---|---|
| GET | `/api/health` | `{"ok":true,"agente":"ara1663","porta":16630}` — verificação de saúde |
| GET | `/api/demo` | resumo da demo determinística |
| POST | `/api/analyze` | analisa sua entrada JSON |

## Como funciona

Confiabilidade = integridade x (1 - contaminação) x min(1, etapas/6); seis etapas documentadas é a cadeia de referência.

## Testes

```bash
make check
```

Fórmulas do núcleo, dicionários trilíngues da página (mesmas chaves EN/PT/ES), os três READMEs e seus links, gráfico determinístico, endpoints health/demo/analyze.

## Privacidade

Roda só em `127.0.0.1`, não envia nada para lugar nenhum, sem telemetria, sem contas. Seus números nunca saem desta máquina.

## Limites honestos

> Caderno apenas educativo: não é laudo forense nem orientação jurídica, e não substitui laboratórios credenciados ou tribunais.

## Licença

MIT — veja [LICENSE](LICENSE).
