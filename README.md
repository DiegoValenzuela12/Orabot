# 🤖 OracionBot
### Prototipos educativos: del código al aula

> Laboratorio literario interactivo para explorar la temática de la oración, su estructura, elementos y algunos ejemplos.

---

## 🌐 Demo en vivo

👉 **[Abrir OracionBot](https://TU_USUARIO.github.io/orabot)**

---

## 📖 Descripción

**OracionBot** es una aplicación web educativa tipo videojuego diseñada para trabajar contenidos de **Lengua Castellana** en el aula. Está construida como un único archivo HTML autocontenido, sin dependencias externas, lista para publicarse con GitHub Pages.

---

## 🗺️ Los 6 Mundos

| # | Mundo | Tema |
|---|-------|------|
| 1 | 🤖 OracionBOT | La oración — Concepción general |
| 2 | 🧪 ElementLAB | Elementos de la oración (sujeto y predicado) |
| 3 | 🗺️ RutaEstructural | Estructura de la oración simple |
| 4 | 🔀 TypeBot | Tipos: afirmativas, negativas e interrogativas |
| 5 | 🔬 TypeoraBot | Estructura y elementos por tipo de oración |
| 6 | 📖 Mapa Lector | Reconocimiento de oraciones en contexto |

---

## ✨ Características

- 🔐 **Pantalla de login** con nombre y avatar emoji personalizado
- 🎮 **6 mundos × 5 niveles** de preguntas de opción múltiple
- ⏱️ **Temporizador** de 25 segundos por nivel con barra visual
- ❤️ **Sistema de vidas** (3 por partida)
- ⭐ **Puntaje dinámico** con bonus por tiempo
- 🎊 **Confeti animado** al responder correctamente
- 🔊 **Sonidos** con Web Audio API (activables/desactivables)
- 🏆 **Ranking persistente** con localStorage
- 👤 **Panel del autor** flotante en esquina superior derecha
- 🤖 **Chatbot IA** integrado (JotForm Agent)
- 📱 **Responsive** — funciona en móvil y escritorio
- 🚀 **Sin dependencias externas** — un solo archivo HTML

---

## 🚀 Publicar con GitHub Pages

### Opción 1 — Desde el navegador

1. Crea un repositorio nuevo en [github.com/new](https://github.com/new)
2. Nómbralo `orabot` (o el nombre que prefieras)
3. Sube el archivo `index.html` y este `README.md`
4. Ve a **Settings → Pages**
5. En *Source*, selecciona `Deploy from a branch` → rama `main` → carpeta `/ (root)`
6. Guarda. En 1–2 minutos tu app estará en:  
   `https://TU_USUARIO.github.io/orabot`

### Opción 2 — Desde la terminal

```bash
# Clona o inicializa el repositorio
git init
git add index.html README.md
git commit -m "🤖 OracionBot - lanzamiento inicial"

# Conecta con GitHub
git remote add origin https://github.com/TU_USUARIO/orabot.git
git branch -M main
git push -u origin main
```

Luego activa GitHub Pages desde **Settings → Pages**.

---

## 📁 Estructura del repositorio

```
orabot/
├── index.html    ← Aplicación completa (autocontenida)
└── README.md     ← Este archivo
```

---

## 🛠️ Tecnologías

| Tecnología | Uso |
|------------|-----|
| HTML5 | Estructura y semántica |
| CSS3 | Estilos, animaciones, gradientes |
| JavaScript (ES6+) | Lógica del juego, audio, confeti |
| Web Audio API | Sonidos generados en tiempo real |
| localStorage | Persistencia del ranking |
| Canvas API | Animación de confeti |
| JotForm Agent | Chatbot de IA integrado |

---

## 👨‍🏫 Autor

**Diego Valenzuela**  
Docente Investigador  
📧 [dvalenzuela@unimagdalena.edu.co](mailto:dvalenzuela@unimagdalena.edu.co)  
📸 [@davs.yf](https://www.instagram.com/davs.yf)

---

## 📄 Licencia

Este proyecto es de uso educativo. Todos los derechos reservados © Diego Valenzuela.
