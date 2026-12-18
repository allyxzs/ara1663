<p align="center"><img src="assets/demo.gif" alt="ARA 1663 demo" width="720"></p>

<p align="center"><img src="assets/logo.svg" alt="ARA 1663 logo" width="120"></p>

# ARA 1663 — Cuaderno de Ciencia Forense

**Cada etiqueta dice si la cadena se mantuvo.**

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![CI](https://github.com/allyxzs/ara1663/actions/workflows/ci.yml/badge.svg)

## Qué hace

Puntúa cuán defendible parece una evidencia ficticia desde integridad, pasos documentados de custodia y riesgo de contaminación.

- **Índice de fiabilidad**
- **Pasos de custodia faltantes**
- **Completitud de la cadena (%)**
- Trilingual interface EN (default) / PT / ES with saved preference
- CLI + local JSON API, deterministic offline demo, chart SVG from the code itself

## Interfaz

![ARA 1663](assets/print.png)

## Gráfico generado por el propio código

![chart](assets/grafico.svg)

## Ejecutar localmente

Solo biblioteca estándar, cero dependencias. (Rust)

```bash
./bin/ara1663 demo
./bin/ara1663 analyze exemplo/input.json
./bin/ara1663 grafico assets/grafico.svg
./bin/ara1663 serve   # http://127.0.0.1:16630
make check
```

## Demo determinista (datos ficticios, 2026-12-18)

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

## Entrada de ejemplo

Mira [`exemplo/input.json`](exemplo/input.json) — datos ficticios y fijos, totalmente sin conexión.

| Field | Meaning | Demo value |
|---|---|---|
| `integrity_percent` | Integridad de la evidencia (%) | 92 |
| `chain_steps_documented` | Pasos de cadena de custodia documentados (de 6) | 5 |
| `contamination_risk_percent` | Riesgo de contaminación (%) | 8 |

## API local

| Method | Route | Description |
|---|---|---|
| GET | `/api/health` | `{"ok":true,"agente":"ara1663","porta":16630}` — verificación de salud |
| GET | `/api/demo` | resumen de la demo determinista |
| POST | `/api/analyze` | analiza tu entrada JSON |

## Cómo funciona

Fiabilidad = integridad x (1 - contaminación) x min(1, pasos/6); seis pasos documentados es la cadena de referencia.

## Pruebas

```bash
make check
```

Fórmulas del núcleo, diccionarios trilingües de la página (mismas claves EN/PT/ES), los tres README y sus enlaces, gráfico determinista, endpoints health/demo/analyze.

## Privacidad

Funciona solo en `127.0.0.1`, no envía nada a ningún sitio, sin telemetría, sin cuentas. Tus números nunca salen de esta máquina.

## Límites honestos

> Cuaderno solo educativo: no es informe forense ni consejo legal, y no sustituye laboratorios acreditados ni tribunales.

## Licencia

MIT — mira [LICENSE](LICENSE).
