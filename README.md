<div align="center">

# 📸 Spin View Stamp

**Prepara tus fotografías para experimentar con Instagram Spin View.**

[![Abrir aplicación](https://img.shields.io/badge/ABRIR%20APLICACI%C3%93N-0CC0DF?style=for-the-badge)](https://goyoaga.github.io/spin-view-stamp/)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Inv%C3%ADtame%20un%20caf%C3%A9-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/arielgoyoaga)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=222222)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-24292F?style=for-the-badge&logo=github&logoColor=white)
![Procesamiento local](https://img.shields.io/badge/Im%C3%A1genes-Procesamiento%20local-2EA44F?style=for-the-badge)
[![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-2EA44F?style=for-the-badge)](LICENSE)

`📱 Móvil y escritorio` · `🔒 Sin subir fotografías` · `🆓 Gratis`

</div>

---

## ✨ ¿Qué es Spin View Stamp?

Herramienta web estática y gratuita que prepara una fotografía JPEG con un perfil EXIF sintético correspondiente a Ray-Ban Meta Smart Glasses 2, para experimentar con el efecto Spin View de Instagram. No requiere cuenta ni instalación.

**[Abrir Spin View Stamp](https://goyoaga.github.io/spin-view-stamp/)**

## ⚙️ Funcionalidades

| Función | Descripción |
| :--- | :--- |
| Carga de imágenes | JPEG/JPG, PNG y WebP, hasta 30 MiB. Selector o arrastrar y soltar. |
| Vista previa | Imagen y metadatos originales cuando se pueden leer. |
| Adaptación | Recorte proporcional centrado a 3024 × 4032 px (3:4). |
| Exportación | JPEG nuevo, calidad configurada al 95 %. |
| EXIF | Perfil generado localmente, sin copiar GPS ni MakerNotes del original. |
| Guardado | Compartir archivo mediante la hoja nativa cuando sea compatible; descarga alternativa. |

### Perfil EXIF de salida

| Campo | Valor |
| :--- | :--- |
| Make | `Meta AI` |
| Model | `Ray-Ban Meta Smart Glasses 2` |
| Orientación | Normal (1) |
| Resolución | 72 dpi |
| Dimensiones EXIF | 3024 × 4032 px |
| GPS | No se copia |

## 🚀 Cómo utilizarla

1. Abre la [aplicación web](https://goyoaga.github.io/spin-view-stamp/).
2. Selecciona o arrastra una fotografía.
3. Revisa la vista previa y la transformación de metadatos.
4. Pulsa **Preparar y guardar**.
5. En iPhone o iPad, elige **Guardar imagen** si aparece la hoja de compartir. En otros casos, descarga el JPEG.
6. Sube el archivo a Instagram sin editarlo previamente y comprueba si Spin View está disponible.

> [!IMPORTANT]
> Instagram puede cambiar sus criterios de activación. La herramienta genera un perfil EXIF concreto, pero no garantiza el efecto en ninguna cuenta, región o versión de Instagram. Los metadatos sintéticos no acreditan el origen real de la fotografía. Este proyecto no está afiliado a Meta, Instagram ni Ray-Ban.

## 🔒 Privacidad y tecnología

La selección, lectura, adaptación y exportación de las imágenes se realizan en el navegador mediante File API, Canvas API y JavaScript nativo. No hay backend, base de datos ni subida de fotografías a servidores.

El sitio incluye GoatCounter para analítica de visitas mediante un script externo. No se envían las fotografías a ese servicio. No se requiere instalar paquetes ni compilar el proyecto.

HEIC/HEIF no está soportado en esta versión. La disponibilidad de la hoja de compartir depende del navegador y del dispositivo.

## 🧰 Ejecutarlo en local

```bash
git clone https://github.com/goyoaga/spin-view-stamp.git
cd spin-view-stamp
python -m http.server 8080
```

Abre [http://localhost:8080](http://localhost:8080) en un navegador moderno. También puedes abrir `index.html` directamente, aunque algunas funciones dependen del contexto del navegador.

## 📦 Estructura y publicación

```text
spin-view-stamp/
├── index.html    # Interfaz
├── style.css     # Estilos
├── app.js        # Procesamiento de imagen, EXIF y guardado
├── .nojekyll     # Publicación estática
├── README.md
└── LICENSE
```

GitHub Pages sirve la aplicación desde `main`, carpeta raíz `/`, sin build.

## 🤝 Sugerencias y mejoras

Puedes comunicar errores o propuestas mediante las [issues del repositorio](https://github.com/goyoaga/spin-view-stamp/issues). Indica el navegador, el dispositivo y los pasos para reproducir el problema, sin adjuntar fotografías privadas.

## 📄 Licencia

[MIT](LICENSE). Se permite el uso, modificación y distribución, incluso comercial, conservando el aviso de copyright y licencia. No concede derechos sobre marcas de terceros.

---

<div align="center">

[by bytehive lab](https://bytehive.pro) · [Apoya el proyecto en Ko-fi](https://ko-fi.com/arielgoyoaga)

</div>
