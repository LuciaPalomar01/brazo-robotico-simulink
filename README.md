# Simulación de un brazo robótico en Simulink y Simscape 🦾

Modelo dinámico de un **brazo robótico de 3 grados de libertad** hecho con **MATLAB Simulink, Simscape y Simscape Multibody**. Las tres articulaciones de rotación se mueven con **motores de corriente continua** modelados a nivel eléctrico y mecánico. Cada motor tiene su propio **controlador PID** para llevar la articulación a una posición de referencia. Los sensores de posición incluyen **errores sistemáticos, ruido gaussiano y retardo**, como los de un sensor real.

| | |
|---|---|
| **Asignatura** | Mecatrónica: Simulación de sistemas mecatrónicos (2º cuatrimestre) |
| **Curso académico** | 2023-2024 |
| **Titulación** | Grado en Ingeniería Informática y Tecnologías Virtuales, Universidad Loyola |
| **Autora** | Lucía Palomar Sánchez (proyecto individual) |
| **Fechas** | Del 4 al 21 de junio de 2024 |
| **Herramientas** | MATLAB R2024a · Simulink · Simscape · Simscape Multibody · Simscape Electrical |

---

## Vídeos de la simulación

Las tres grabaciones de la simulación en *Mechanics Explorer* están en [`videos/`](videos):

- [simulacion1.mp4](videos/simulacion1.mp4)
- [simulacion2.mp4](videos/simulacion2.mp4)
- [simulacion3.mp4](videos/simulacion3.mp4)

## El mecanismo

El brazo tiene una columna vertical de 100 cm y tres eslabones móviles:

| Eslabón | Forma | Medidas | Material |
|---|---|---|---|
| 1 (verde) | Cilindro + barra horizontal | Cilindro r = 15 cm, h = 100 cm · barra 45 × 10 × 10 cm | Latón (8100 kg/m³) |
| 2 (amarillo) | Barra | 40 × 10 × 10 cm | Latón |
| 3 (naranja) | Barra | 35 × 10 × 10 cm | Latón |

**Tabla de Denavit-Hartenberg:**

| Articulación | θ | d | a | α |
|---|---|---|---|---|
| 1 | 90° + q1 | 100 cm | 45 cm | 0° |
| 2 | q2 | 0 | 40 cm | −90° |
| 3 | q3 | 0 | 35 cm | 0° |

## Qué incluye el modelo

Cada articulación tiene su propia cadena **sensor → controlador → motor**:

```
 Referencia ──►(+)──► PID ──► Saturación ──► Motor DC ──► Revolute Joint ──┐
               ▲−                            (V → par)                     │
               └──── Sensor (error sistemático + ruido + retardo) ◄────────┘
```

- **Articulaciones** (*Revolute Joint*) con muelle y amortiguamiento internos. La 2 y la 3 tienen límites de giro de ±165° para que los eslabones no choquen.
  - Articulación 1: amortiguamiento 74 N·m/(deg/s), sin muelle, giro libre de 360°.
  - Articulación 2: muelle 10 N·m/deg, amortiguamiento 48 N·m/(deg/s).
  - Articulación 3: amortiguamiento 140 N·m/(deg/s), sin muelle.
- **Motores DC** (Simscape): fuente de tensión controlada, resistencia de 6,8 Ω, inductancia de 0,076 H, convertidor electromecánico, inercia de 0,048 kg·m², amortiguador de 0,0038 N·m·s/rad y sensor de par. Las constantes de los convertidores (330, 256 y 500 V·s/rad) se multiplicaron respecto a los valores base para que los motores pudieran mover los eslabones de latón.
- **Sensores de posición** que se comportan como sensores reales:
  - Articulación 1: ruido gaussiano (varianza 0,01).
  - Articulación 2: error sistemático de 0,025, ruido gaussiano y un retardo de primer orden de 0,14 s.
  - Articulación 3: ruido gaussiano y un retardo de primer orden de 0,32 s.
- **Controladores PID**, ajustados a mano, con una **saturación** de tensión para no superar el voltaje máximo del motor (±9,4 V; ×5 en la articulación 2, que soporta más carga):

| Articulación | P | I | D | Referencia |
|---|---|---|---|---|
| 1 | 1 | 0 | 0 | — |
| 2 | 1 | 0,1 | 0 | −50° |
| 3 | 1 | 0,002 | 2 | −80° |

  La parte integral de la articulación 2 elimina el error en régimen permanente que provoca el muelle, y la derivativa de la articulación 3 reduce la sobreoscilación.

- **Osciloscopios** (*Scope*) para comparar la referencia con la posición medida de cada articulación.

## Cómo ejecutarlo

1. Abre `brazo_robotico.slx` en **MATLAB R2024a o posterior**. Necesitas Simulink, Simscape, Simscape Multibody y Simscape Electrical.
2. Pulsa **Run**. La simulación dura 100 s.
3. Se abre *Mechanics Explorer* con la animación 3D del brazo. Abre los *Scope* de los controladores para ver cómo cada articulación llega a su referencia.

> No se ha vuelto a ejecutar al publicarlo, porque no había MATLAB disponible. Los vídeos de `videos/` son la grabación de la simulación hecha en su momento con este mismo modelo.

## Estructura del repositorio

```
├── brazo_robotico.slx   # modelo Simulink/Simscape completo
└── videos/              # grabaciones de la simulación
```

## Historial

- **20/06/2024:** versión entregada.
- **21/06/2024:** se añaden osciloscopios para ver la referencia y la posición de cada articulación.

---

*Proyecto académico individual de la asignatura de Mecatrónica, Grado en Ingeniería Informática y Tecnologías Virtuales (Universidad Loyola).*
