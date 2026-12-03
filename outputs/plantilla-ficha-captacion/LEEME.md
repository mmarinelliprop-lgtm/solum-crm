# Plantilla Ficha de Captación Solum

Archivo: `Plantilla_Ficha_Captacion_Solum.pptx` (1 diapositiva vertical, 1080 x 1920 px, para historia o flyer digital).
Se abre en PowerPoint, Google Slides o se importa en Canva (Importar archivo).

## Cómo rellenar
- Reemplazar cada `{{TOKEN}}` por el dato de la propiedad.
- Fotos: usar "Cambiar imagen" sobre `foto_principal` y `foto_grilla_1` a `foto_grilla_4`, para conservar posición y recorte.
- Si un dato no figura, borrar el grupo completo `celda_NN` (icono, etiqueta y valor). No poner "s/d" ni inventar.
- Una ficha por propiedad: duplicar la diapositiva.

## Tokens
| Token | Contenido | Ejemplo |
|---|---|---|
| `{{CIUDAD}}` | Ciudad, en el badge | ROSARIO |
| `{{ASESOR}}` | Nombre del asesor que tiene la propiedad, en el pie | Martina Marinelli |
| `{{ETIQUETA}}` | Texto superior | EN VENTA |
| `{{DIRECCION}}` | Dirección | Paraguay 1618 |
| `{{ZONA}}` | Zona o ciudad | Centro, Rosario |
| `{{PRECIO}}` | Precio de publicación, sin USD | 79.000 |
| `{{CUBIERTOS}}` | M² cubiertos | 47,05 |
| `{{SEMICUBIERTOS}}` | M² semicubiertos | 4,51 |
| `{{LOTE}}` | Lote en m² | 360 |
| `{{DORMITORIOS}}` | Dormitorios | 1 |
| `{{BANOS}}` | Baños | 1 |
| `{{AMBIENTES}}` | Ambientes | 2 |
| `{{COCHERA}}` | Cochera | No |
| `{{PILETA}}` | Pileta | Sí |
| `{{ANTIGUEDAD}}` | Antigüedad | 14 años |
| `{{ESTADO}}` | Estado | Excelente |
| `{{PISO}}` | Piso | 8.º al frente |
| `{{ORIENTACION}}` | Orientación | Oeste |
| `{{DESCRIPCION}}` | Descripción, hasta unos 300 caracteres | texto del aviso |

## Marca
- Colores: `#17355B`, `#B6A284`, `#FFFFFF`, `#F8F8F8`.
- Fuentes: Montserrat (Bold y SemiBold) y Great Vibes. Hay que tenerlas instaladas.
- El pie solo muestra el nombre del asesor (`{{ASESOR}}`), en Great Vibes. El badge de ciudad es `{{CIUDAD}}`.
- La ficha no lleva comparables ni valor por m².
