# 💕 Carta de Amor - Instrucciones de Configuración

## 📁 Estructura de Carpetas

Crea las siguientes carpetas en el mismo lugar donde tengas el archivo `carta-amor-snoopy.html`:

```
📂 Tu Carpeta/
├── 📄 carta-amor-snoopy.html
├── 📂 images/
│   ├── snoopy-header-left.png
│   ├── snoopy-header-right.png
│   ├── snoopy-top-left.png
│   ├── snoopy-bottom-right.png
│   ├── snoopy-left.png
│   ├── snoopy-right.png
│   └── snoopy-frame.png
├── 📂 photos/
│   ├── foto1.jpg
│   ├── foto2.jpg
│   └── foto3.jpg
└── 📂 music/
    ├── perfect.mp3
    ├── all-of-me.mp3
    ├── thinking-out-loud.mp3
    └── a-thousand-years.mp3
```

## 🖼️ Imágenes de Snoopy

Descarga imágenes de Snoopy y colócalas en la carpeta `images/` con estos nombres:

1. **snoopy-header-left.png** - Imagen de Snoopy para el encabezado (izquierda)
2. **snoopy-header-right.png** - Imagen de Snoopy para el encabezado (derecha)
3. **snoopy-top-left.png** - Imagen de Snoopy para esquina superior izquierda de la carta
4. **snoopy-bottom-right.png** - Imagen de Snoopy para esquina inferior derecha de la carta
5. **snoopy-left.png** - Imagen de Snoopy para decorar el título de la galería (izquierda)
6. **snoopy-right.png** - Imagen de Snoopy para decorar el título de la galería (derecha)
7. **snoopy-frame.png** - Imagen de Snoopy para decorar los marcos de fotos

**Consejo**: Busca imágenes PNG con fondo transparente para mejor resultado.

## 📸 Tus Fotos

Coloca tus fotos en la carpeta `photos/`:
- **foto1.jpg** - Tu primera foto especial
- **foto2.jpg** - Tu segunda foto
- **foto3.jpg** - Tu tercera foto

Puedes usar formatos: .jpg, .jpeg, .png

## 🎵 Tu Música

Coloca tus archivos de música en formato MP3 en la carpeta `music/`:
- **perfect.mp3**
- **all-of-me.mp3**
- **thinking-out-loud.mp3**
- **a-thousand-years.mp3**

**Importante**: Los archivos deben ser formato MP3 para que funcionen correctamente.

### Cómo conseguir archivos MP3:
1. Puedes convertir canciones que tengas usando convertidores online
2. O renombra tus archivos MP3 existentes a los nombres indicados arriba

## ✏️ Personalizar el Contenido

Abre el archivo `carta-amor-snoopy.html` con un editor de texto (Notepad++, VS Code, etc.) y busca la sección **"CONFIGURACIÓN"** alrededor de la línea 530.

### Cambiar las Canciones:
```javascript
const SONGS = [
    {
        title: "Nombre de tu canción",
        artist: "Nombre del artista",
        url: "./music/nombre-archivo.mp3"
    }
];
```

### Cambiar las Fotos y sus Textos:
```javascript
const PHOTOS = [
    {
        src: "./photos/tu-foto.jpg",
        caption: "Tu texto personalizado aquí ♡"
    }
];
```

### Cambiar la Carta:
Busca la variable `LETTER_TEXT` y escribe tu carta personalizada.

### Cambiar la Firma:
Busca la variable `SIGNATURE` y cambia el nombre.

## 🚀 Cómo Abrir la Página

1. Asegúrate de que todas las carpetas estén creadas con los archivos correspondientes
2. Haz doble clic en `carta-amor-snoopy.html`
3. Se abrirá en tu navegador predeterminado

## ❓ Problemas Comunes

### Las imágenes no aparecen:
- Verifica que los nombres de archivo sean exactamente iguales (con minúsculas)
- Asegúrate de que las imágenes estén en la carpeta `images/`

### La música no suena:
- Verifica que los archivos sean formato MP3
- Verifica que los nombres coincidan exactamente
- Algunos navegadores requieren que hagas clic en la página antes de reproducir audio

### Las fotos no se ven:
- Verifica que las fotos estén en la carpeta `photos/`
- Asegúrate de que los nombres coincidan con los del código

## 💡 Consejos

- Usa imágenes de Snoopy PNG con fondo transparente para mejor apariencia
- Las fotos se ven mejor si tienen un tamaño similar (recomendado: 800x600px)
- Asegúrate de que los archivos MP3 no sean muy pesados (máximo 10MB cada uno)

---

¡Disfruta creando tu carta de amor! ♡
