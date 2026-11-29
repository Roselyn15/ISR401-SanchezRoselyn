# ISR401-SanchezRoselyn

Repositorio personal de **Ingeniería de Requerimientos (ISR-401)**, Facultad de
Ciencias de la Computación, Universidad Técnica Estatal de Quevedo.

- **Estudiante:** Sánchez Centeno Roselyn Andreina
- **Paralelo:** A (cuarto nivel)

## Contenido del repositorio

| Carpeta | Actividad | Archivo principal |
|---|---|---|
| `FORM-TL-01/` | Taller formativo de tipos de requisitos | `main.tex` |
| `TA-IND-01/` | Actividad sumativa: IEEE 29148 y tipos de requisitos de Shein | `main.tex` |
| `TA-IND-02/` | Priorización de requisitos con MoSCoW, Kano y votación ponderada | `main.tex` |

Cada carpeta contiene sus fuentes LaTeX, su bibliografía y el PDF compilado.

## Compilador y dependencias

- **Compilador:** pdfLaTeX (TeX Live 2023 o superior, o MiKTeX 24.x).
- **Bibliografía:** BibTeX con el estilo `IEEEtran` (`IEEEtran.bst`).
- **Paquetes LaTeX:** `inputenc`, `fontenc`, `cmap`, `babel-spanish`, `geometry`,
  `microtype`, `graphicx`, `float`, `placeins`, `booktabs`, `longtable`, `array`, `tabularx`,
  `pdflscape`, `subcaption`, `enumitem`, `xcolor`, `caption`, `cite`, `hyperref`.
- **Alternativa sin instalación:** [Tectonic](https://tectonic-typesetting.github.io/).

## Cómo compilar TA-IND-01

Desde la carpeta `TA-IND-01/`:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

El orden importa: la primera pasada genera los auxiliares, `bibtex` procesa
`referencias.bib` y las dos pasadas finales resuelven citas y referencias
cruzadas. El resultado es `TA-IND-01/main.pdf`.

Con Tectonic basta un comando (resuelve BibTeX automáticamente):

```bash
tectonic main.tex
```

## Cómo compilar FORM-TL-01

Desde la carpeta `FORM-TL-01/`:

```bash
pdflatex main.tex
pdflatex main.tex
pdflatex entrega.tex
```

`main.pdf` es el informe y `entrega.pdf` es la hoja de una página para el SGA.

## Figuras

Las capturas propias del sistema Shein están en `TA-IND-01/figuras/` con los
nombres `cap01_pantalla_inicio.jpeg`, `cap02_busqueda_catalogo.jpeg`,
`cap03_carrito_compra.jpeg` y `cap04_pantalla_pago.jpeg`. El informe las
inserta con `\includegraphics` en dos figuras de dos paneles cada una.

## Estructura de TA-IND-01

```
TA-IND-01/
  main.tex            Informe (descripción, resumen, glosario, requisitos,
                      clasificación, autoevaluación, reflexión)
  referencias.bib     Bibliografía en formato IEEE
  main.pdf            PDF compilado
  figuras/            Capturas propias de Shein
```

## Uso de inteligencia artificial

- **Herramientas:** Claude (Anthropic, Sonnet 5.5) y OpenCode (Big Pickle /
  `big-pickle`), noviembre de 2026.
- **Propósito:** Claude apoyó la estructura inicial del repositorio, las
  plantillas vacías de CSV, tablas, boletas y consentimiento, el formato de las
  preguntas Kano, el script `clasificar_kano.py` y la orientación metodológica.
  OpenCode ayudó a adaptar los instrumentos al dominio, escribió
  `calcular_spearman.py` y las validaciones, redactó borradores de resultados,
  comparación y decisión, revisó ortografía, corrigió errores de compilación y
  revisó el repositorio para detectar errores o información faltante. La
  estudiante siguió los planes y las evaluaciones recibidas, incluida la de esta
  entrega, y verificó cada recomendación contra los datos.
- **Autoría y verificación:** los enunciados, los datos reales, la clasificación,
  la decisión final y las correcciones fueron revisados y asumidos por la
  estudiante; no se generaron participantes, respuestas ni votos artificiales.
- **Declaración completa:** sección de IA de `TA-IND-01/main.tex`,
  `FORM-TL-01/main.tex` y sección 9 de `TA-IND-02/main.tex`.

### Prompts utilizados

Revisión de ortografía y gramática del texto final:

```text
Corrige únicamente la ortografía y la gramática del siguiente texto en
español. No cambies el contenido, el orden de las ideas ni el significado
técnico; no agregues ni elimines párrafos. Conserva los términos técnicos
de ISO/IEC/IEEE 29148:2018 y de ISO/IEC 25010:2023 tal como están escritos.
Devuelve el texto corregido y, al final, una lista de las correcciones
realizadas con la palabra original y la corregida.
```

Verificación: cada corrección se comparó con el texto original y se conservó
solo cuando corregía una falta real; las cifras, las métricas y los
identificadores de requisito no se modificaron.

## TA-IND-02: Priorización con MoSCoW, Kano y votación ponderada

### Archivos

- `TA-IND-02/main.tex`: archivo principal (fuente en LaTeX).
- `TA-IND-02/main.pdf`: PDF compilado del informe.
- `TA-IND-02/referencias.bib`: referencias en estilo IEEE.
- `TA-IND-02/secciones/`: catálogo de 20 requisitos, clasificación MoSCoW con control de esfuerzo, instrumento y resultados Kano, ponderación, comparación y decisión.
- `TA-IND-02/datos/`: archivo `kano_respuestas.csv` con la transcripción digital de apoyo de cinco cuestionarios Kano, realizada el 28 de noviembre de 2026 a partir de la aplicación declarada del 27 de noviembre. Los registros originales de las respuestas no fueron conservados. También contiene `votacion.csv`, con los valores transcritos de las tres boletas impresas identificadas como V2, V3 y V4, disponibles mediante fotografías; no se dispone de marcas temporales que permitan establecer cuándo fueron completadas. Incluye además `ponderacion_escala3a5.csv`, `moscow.csv`, archivos de clasificación y scripts de cálculo.
- `TA-IND-02/evidencias/MANIFIESTO.md`: manifiesto de las evidencias disponibles, con sus metadatos y las limitaciones de procedencia correspondientes.
- `TA-IND-02/formatos/boleta_votacion_para_llenar.tex` y `.pdf`: plantilla de boleta en blanco para distribuir 100 puntos entre los requisitos R01–R20; instrucciones en `TA-IND-02/formatos/LEEME.md`.
- `TA-IND-02/entrega.tex` y `TA-IND-02/entrega.pdf`: PDF de una página para el SGA.

### Compilador

- `pdflatex` y `bibtex` (TeX Live o MiKTeX)

### Dependencias

Los paquetes usados en `main.tex` y sus secciones son `inputenc`, `fontenc`, `cmap`, `babel-spanish`, `booktabs`, `graphicx`, `float`, `placeins` e `hyperref`. La bibliografía se procesa con BibTeX y el estilo `IEEEtran` (`IEEEtran.bst`), incluido en TeX Live y MiKTeX. El cálculo de Spearman usa Python 3 con la biblioteca estándar (`csv`, `math`, `collections`, `pathlib`).

### Cómo compilar

```
cd TA-IND-02
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
pdflatex entrega.tex
pdflatex entrega.tex
```

El resultado es `TA-IND-02/main.pdf` y la hoja de una página `TA-IND-02/entrega.pdf`. La boleta en blanco se genera aparte, sin BibTeX:

```
cd TA-IND-02
pdflatex formatos/boleta_votacion_para_llenar.tex
```

Para reproducir la correlación ($\rho = 0{,}7613$) con los CSV ya completos se ejecuta:

```bash
python datos/calcular_spearman.py
```

## Notas de entrega

- El PDF de la tarea del SGA debe tener **una sola página** con los datos
  informativos y la URL del repositorio en una sola línea.
- La fecha de cierre de TA-IND-01 es el **sábado 7 de noviembre de 2026, 23:59**.
- La fecha de cierre de TA-IND-02 es el **sábado 28 de noviembre de 2026, 23:59**.

