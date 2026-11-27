# ⏳ Cuenta atrás para peques

### 👉 [Abrir la app: rjrinconservices.github.io/cuentaAtrasKids](https://rjrinconservices.github.io/cuentaAtrasKids/)

Un temporizador muy visual pensado para niños y niñas que todavía no entienden bien el paso del tiempo. En lugar de números, ven cómo el tiempo **se va gastando**: un disco de color que se vacía, unas bolitas que desaparecen y un amigo que camina hasta la meta.

Funciona en el navegador del móvil, la tablet o el ordenador, tanto **en vertical como en apaisado**. Es un único archivo HTML, sin dependencias ni conexión a internet.

## ✨ Qué hace

**Para los peques**
- 🟢 **Disco que se vacía**: un quesito grande que, en modo semáforo, cambia de verde a amarillo y luego a rojo cuando queda poco.
- ⚪ **Bolitas**: cada una equivale a un trozo de tiempo (1 minuto, 10 segundos o 5 minutos según la duración) y se encogen hasta desaparecer.
- 🦊 **Un amigo que camina** hasta la bandera 🏁: zorro, conejo, unicornio, gato, perro, cerdo, dinosaurio o **cualquier emoji** que elijas con ➕. Cuando queda poco tiempo, el amigo del centro se pone nervioso y tiembla.
- 🔟 **Últimos 10 segundos** con números grandes y tic-tac opcional.
- 🎉 **Fiesta al terminar**: melodía, vibración y lluvia de confeti.

**Para los mayores**
- Botones rápidos de 5, 10, 15, 20 y 30 minutos. Cada uno muestra en pequeño qué parte de una hora es.
- **Colores configurables**: color de fondo (oscuros o claro) y color del tiempo (quesito, bolitas y barra), en modo semáforo o con un color fijo. Con 🎨 puedes elegir cualquier color.
- Ajuste manual de minutos y segundos (en saltos de 15 s). Mantén pulsado + o − para ir más rápido.
- Durante la cuenta: **pausa**, **+1 minuto** y **salir** (hay que pulsar dos veces, así no se cancela sin querer).
- Opciones de sonido, tic-tac final y reloj en números.
- Mantiene la pantalla encendida mientras corre el tiempo (si el navegador lo permite).
- Recuerda el último tiempo, el amigo y las opciones elegidas.

## 🚀 Cómo usarla

### Online
La app está publicada en GitHub Pages: **<https://rjrinconservices.github.io/cuentaAtrasKids/>**

### En el ordenador
Abre `index.html` con doble clic. Y listo.

### En tu propia web
Si quieres publicar tu propia copia, estas son algunas opciones gratuitas:

- **Netlify Drop**: entra en <https://app.netlify.com/drop> y arrastra la carpeta del proyecto.
- **GitHub Pages**: sube el proyecto a un repositorio y activa *Settings → Pages* sobre la rama `main`.
- **Cloudflare Pages**, **Vercel** o cualquier hosting estático.

Después, ábrela en el móvil y añádela a la pantalla de inicio para que se abra a pantalla completa, como una app:
- **iPhone (Safari)**: botón Compartir → *Añadir a pantalla de inicio*.
- **Android (Chrome)**: menú ⋮ → *Añadir a pantalla de inicio* / *Instalar app*.

## 🛠️ Personalizar

Todo está en `index.html`:

| Qué cambiar | Dónde |
|---|---|
| Amigos disponibles | constante `CHARS` |
| Emojis sugeridos en el selector ➕ | constante `SUGGEST` |
| Tiempos rápidos | constante `PRESETS` |
| Colores de fondo disponibles | constante `BGS` |
| Colores del tiempo disponibles | constante `PROGS` |
| Melodía final | función `fanfare()` |

## 📁 Archivos

```
index.html   La app completa (HTML + CSS + JavaScript)
README.md    Este documento
LICENSE      Licencia MIT
```

## 📄 Licencia

Proyecto libre y gratuito bajo licencia [MIT](LICENSE): puedes usarlo, copiarlo, modificarlo y compartirlo como quieras.
