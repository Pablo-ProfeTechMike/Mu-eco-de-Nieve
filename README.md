# ⛄ Escena Invernal Animada (CSS Art + HTML5 Canvas)

Aplicación web autocontenida en un único archivo HTML que recrea una noche invernal con un muñeco de nieve ilustrado mediante **CSS puro** y una simulación realista de caída de nieve renderizada a 60 FPS en **HTML5 Canvas**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## Características principales

* **Cero dependencias externas:** Todo el marcado, estilos y lógica residen en un solo archivo `index.html`. No requiere compiladores, librerías ni conexión a internet.
* **Muñeco de nieve en CSS puro:**
  * Tres esferas con sombreado interno (`box-shadow: inset`) para simular volumen y profundidad 3D.
  * Accesorios construidos exclusivamente con geometría CSS: sombrero de copa con cinta roja, bufanda con flecos animados, brazos de rama articulados, botones de carbón, sonrisa punteada y nariz de zanahoria creada mediante bordes transparentes.
  * Animación fluida de balanceo (`@keyframes`) con pivote en la base.
* **Sistema de partículas en Canvas (60 FPS):**
  * Más de 180 copos de nieve generados dinámicamente con efecto *parallax* (tamaño, opacidad y velocidad variables según la profundidad).
  * Movimiento horizontal oscilatorio impulsado por funciones trigonométricas (`Math.sin` / `Math.cos`) para simular ráfagas suaves de viento.
* **Diseño responsivo (`100vw` × `100vh`):** Se adapta automáticamente a cualquier resolución de pantalla sin barras de desplazamiento.

---

## 🚀 Instalación y uso

1. Clona este repositorio o descarga el archivo `index.html`:
   ```bash
   git clone https://github.com/Pablo-ProfeTechMike/Mu-eco-de-Nieve.git
