# Plantilla Ficha de Comparable Solum

Archivo: `Plantilla_Ficha_Comparable_Solum.pptx` (1 diapositiva A4 vertical, 1080 x 1527 px).
Se puede abrir en PowerPoint, Google Slides o importar en Canva (Importar archivo).

## Cómo rellenar
- Reemplazar cada `{{TOKEN}}` por el dato del aviso.
- Fotos: usar "Cambiar imagen" sobre `foto_principal` y `foto_grilla_1` a `foto_grilla_4`, para conservar posición y recorte.
- Si un dato no figura en el aviso, borrar el grupo completo `celda_NN` (icono, etiqueta y valor). No poner "s/d" ni inventar.
- Una ficha por comparable: duplicar la diapositiva.

## Tokens
| Token | Contenido | Ejemplo |
|---|---|---|
| `{{N}}` | Número de comparable | 1 |
| `{{DIRECCION}}` | Dirección | Dorrego y 9 de Julio |
| `{{PRECIO}}` | Valor de la propiedad, sin USD | 70.000 |
| `{{CUBIERTOS}}` | M² cubiertos | 34 |
| `{{SEMICUBIERTOS}}` | M² semicubiertos | 3 |
| `{{M2_HOMOG}}` | M² homogeneizados | 35,5 |
| `{{DORMITORIOS}}` | Dormitorios | 1 |
| `{{BANOS}}` | Baños | 1 |
| `{{AMBIENTES}}` | Ambientes | 2 |
| `{{PISO}}` | Piso | 8.º al frente |
| `{{ORIENTACION}}` | Orientación | Oeste |
| `{{ANTIGUEDAD}}` | Antigüedad | 14 años |
| `{{ESTADO}}` | Estado | Excelente |
| `{{PUBLICADO}}` | Tiempo publicado según el portal | 308 días |
| `{{COCHERA}}` | Cochera | 1 |
| `{{VALOR_M2}}` | Valor por m², sin USD | 1.972 |

## Reglas de cálculo
- Departamento: m² homogeneizados = cubiertos + 50% de semicubiertos.
- Casa o PH: cubiertos + 33% de galería + 10% del lote.
- Valor por m² = valor de la propiedad ÷ m² homogeneizados, redondeado a entero.

## Marca
- Colores: `#17355B`, `#B6A284`, `#FFFFFF`, `#F8F8F8`.
- Fuentes: Montserrat (Bold y SemiBold) y Great Vibes. Hay que tenerlas instaladas.
- El badge y el pie están configurados para Rosario. Para Cañada de Gómez: badge `CAÑADA DE GÓMEZ` e Instagram `@solumcdg`.
