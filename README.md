# Generador de Tasa de Cambio

Aplicación web para crear y descargar imágenes profesionales con tasas de cambio entre pesos colombianos (COP) y bolívares venezolanos (VES). Está diseñada para cambistas y negocios que necesitan publicar cotizaciones actualizadas en WhatsApp, Instagram y otras redes sociales.

**Demo:** [juangarcesco.github.io/cambios-dbjg](https://juangarcesco.github.io/cambios-dbjg/)

## Vista previa

La aplicación permite editar el título, la fecha o subtítulo y ambas tasas de cambio antes de generar una imagen vertical lista para compartir.

## Características

- Conversión bidirecional entre COP y VES.
- Vista previa instantánea antes de descargar.
- Exportación en formato JPEG con una calidad del 95 %.
- Imagen vertical de 640 × 1020 píxeles.
- Tablas automáticas con valores predefinidos.
- Diseño responsive para escritorio y dispositivos móviles.
- Formato numérico localizado para Colombia.
- Sin proceso de compilación ni dependencias JavaScript.
- Fuentes cargadas desde Google Fonts.

## Uso

1. Abre la aplicación desde la [demostración publicada](https://juangarcesco.github.io/cambios-dbjg/) o desde `index.html`.
2. Escribe el título del negocio.
3. Opcionalmente, añade una fecha, horario o usuario de redes sociales.
4. Introduce la tasa de **pesos a bolívares**.
5. Introduce la tasa de **bolívares a pesos**.
6. Selecciona **Generar imagen**.
7. Selecciona **Descargar JPG** para guardar el resultado.

Las dos tasas deben ser números mayores que cero.

## Fórmulas

### Pesos a bolívares

```text
Bolívares = Pesos colombianos ÷ tasa COP → VES
```

Ejemplo:

```text
10.000 COP ÷ 6,09 = 1.642,00 BS
```

### Bolívares a pesos

```text
Pesos colombianos = Bolívares × tasa VES → COP
```

Ejemplo:

```text
5.000 BS × 4,25 = 21.250 COP
```

Los valores se muestran con separadores de miles y decimales configurados mediante `Intl`/`toLocaleString` con el idioma `es-CO`.

## Ejecución local

No requiere instalación de paquetes. Puedes abrir `index.html` directamente en un navegador moderno o iniciar un servidor local:

```bash
git clone https://github.com/juangarcesco/cambios-dbjg.git
cd cambios-dbjg
python3 -m http.server 8000
```

Después, visita `http://localhost:8000`.

## Estructura del proyecto

```text
cambios-dbjg/
├── index.html  # Interfaz y campos de configuración
├── style.css   # Diseño responsive y estilos visuales
├── script.js   # Generación y descarga mediante Canvas
└── README.md
```

## Personalización

Los principales ajustes visuales están definidos en `script.js`:

| Variable | Descripción |
| --- | --- |
| `CARD_W` | Ancho de la imagen |
| `CARD_H` | Alto de la imagen |
| `COP_COL` | Color asociado a COP |
| `VES_COL` | Color asociado a VES |
| `GOLD` | Color dorado principal |
| `BG` | Color de fondo |

Los valores monetarios incluidos en ambas tablas se pueden modificar desde los arreglos `copVals` y `bsVals` en `script.js`.

La interfaz utiliza HTML5 Canvas y no almacena las tasas ni transmite los datos ingresados a un servidor.

## Tecnologías

- HTML5
- CSS3
- JavaScript
- Canvas API
- Google Fonts

## Compatibilidad

Funciona en las versiones recientes de navegadores con soporte para HTML5 Canvas, como Chrome, Edge, Firefox y Safari.

## Contribuciones

Las contribuciones son bienvenidas. Para proponer cambios:

1. Crea una rama desde `main`.
2. Realiza cambios pequeños y específicos.
3. Prueba la aplicación en un navegador.
4. Abre un pull request con una descripción clara del problema y la solución.

## Nota

Las tasas deben ser verificadas por el negocio antes de publicarse. Los valores mostrados son referencias y pueden variar.
