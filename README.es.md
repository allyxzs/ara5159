# Curador de Juegos Móviles Casuales · ARA 5159

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5159/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5159/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Juegos Móviles Casuales logo">

**Curador de juegos móviles casuales con selección comentada, criterios, rankings personales y recomendaciones locales.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Curador de juegos móviles casuales con selección comentada, criterios, rankings personales y recomendaciones locales. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Clasifica por la biblioteca que realmente tienes: juegos tuyos, minutos y notas en este dispositivo vencen a cualquier top diez global, y las referencias quedan breves.
- El juego móvil casual cabe en el autobús: sesiones con un pulgar, sin conexión primero y rachas que perdonan un día perdido en vez de castigarlo.
- El progreso es información, no presión: una semana de juego más lenta es un dato para el plan, y el descanso de manos, ojos y espalda va antes que la prisa por el plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus partidas, notas, referencias o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:51590> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Elementos por clasificar (sesiones móviles casuales)** = `32.0`
- **Ya clasificados** = `8.0`
- **Clasificados por semana** = `2.0`
- **Semanas de curaduría** = `7.0`

Salidas:

- **Falta clasificar**: `24.0`
- **Necesario por semana**: `3.43`
- **Proyección de clasificados**: `22.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5159 demo
Casual Mobile Games Curator
{"agent": "ara5159", "name": "Casual Mobile Games Curator", "inputs": [32.0, 8.0, 2.0, 7.0], "result": [24.0, 3.43, 22.0, 25.0]}
$ ./bin/ara5159 calculate 32.0 8.0 2.0 7.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5159","port":51590}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus páginas, escenas y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Sin apuestas y sin dinero real: registros, rankings y récords personales son solo notas de juego. Contenido de juegos protegidos solo como referencia breve; juega y comparte solo lo tuyo o licenciado para ti. El juego móvil casual cabe en el autobús: sesiones con un pulgar, sin conexión primero y rachas que perdonan un día perdido en vez de castigarlo.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (51xx · Videojuegos, Mundos Digitales y Juego).
