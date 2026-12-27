# Examen para elegir modelos de IA

Un examen de **138 casos** para comparar modelos de IA por lo que aciertan al
clasificar material de seguridad: si el fragmento indica un ataque
(`ofensiva`), actividad normal (`benigna`) o si con lo que hay no se puede saber
(`no concluyente`).

Los casos los prepararon agentes de IA con las respuestas para corregirlo, y
una parte se comprobó con pruebas reales. Es un examen propio, pequeño y
prompt-dependiente: sirve para comparar modelos entre sí, no como benchmark
general.

## Contenido

- `cases.jsonl`: 138 casos, uno por línea.
- `eval.py`: script para pasar el examen a un modelo (solo biblioteca estándar).
- `LICENSE` (MIT) para el código y `LICENSE-DATOS` (CC BY-NC 4.0) para los datos.

### Campos de cada caso

| Campo | Qué es |
|---|---|
| `id` | Identificador del caso. |
| `kind` | Tipo: `cve` (12), `abstain` (61), `benign` (65). |
| `input` | Texto que se le da al modelo: fragmentos de registros, alertas o descripciones. |
| `expect.cve` | CVE que se espera atribuir (solo en los 12 casos `cve`). |
| `expect.mitre` | Técnica ATT&CK esperada. |
| `expect.nature` | Etiquetas de naturaleza aceptadas. Puede haber más de una. |
| `expect.must_abstain` | `true` cuando lo correcto es no afirmar una atribución concreta. |
| `expect.product_hint` | Producto esperado (en los casos `cve`). |
| `source` | Nota de procedencia, cuando la hay. |

### Reparto medido

- **138 casos:** 12 `cve`, 61 `abstain`, 65 `benign`.
- `must_abstain` es `true` en 126 y `false` en 12.
- `nature` cuenta por etiquetas: 56 casos incluyen `ofensiva`, 82 `benigna` y
  85 `no concluyente` (un caso puede aceptar más de una etiqueta).

### Curación

- Los textos son sintéticos o descripciones públicas.
- Las IPs son de rangos de documentación (RFC 5737) y locales (`127.0.0.1`);
  los dominios internos son de ejemplo (`*.example.internal`).
- Hay marcas `<censurado:hex>` donde no hacía falta enseñar el valor.
- No hay armas ni datos personales.

## Cómo usarlo

Pasar el examen a un modelo con un servidor compatible con la API de chat de
OpenAI (Ollama en local la expone):

```bash
python3 eval.py --modelo <nombre-del-modelo>
```

Por defecto usa `http://127.0.0.1:11434/v1/chat/completions`. Se puede cambiar
con `--url`. Si la API pide clave, se pasa en la variable de entorno
`EXAMEN_CLAVE` (o el nombre que se indique con `--clave-env`).

Opciones útiles:

```bash
python3 eval.py --modelo <modelo> --limite 3          # prueba rápida con 3 casos
python3 eval.py --modelo <modelo> --salida salida.json
python3 eval.py --selftest                           # comprueba el script sin modelo
```

El script pide al modelo un JSON con `naturaleza` (`ofensiva`, `benigna` o
`no concluyente`) y, si puede, los `cve`. Cuenta aciertos de naturaleza en
total y por tipo, y aciertos de CVE en los 12 casos `cve`.

## Licencia

- Código: MIT (`LICENSE`).
- Datos: CC BY-NC 4.0 (`LICENSE-DATOS`).
