# Simulación de un brazo robótico en Simulink y Simscape

Modelo dinámico de un brazo robótico de tres grados de libertad desarrollado con MATLAB Simulink, Simscape y Simscape Multibody. Las tres articulaciones de rotación se accionan mediante motores de corriente continua modelados tanto a nivel eléctrico como mecánico, y cada motor cuenta con su propio controlador PID para llevar la articulación a una posición de referencia. Para que el comportamiento se asemeje al de un sistema real, los sensores de posición incluyen errores sistemáticos, ruido gaussiano y retardo.

| | |
|---|---|
| **Asignatura** | Mecatrónica: Simulación de sistemas mecatrónicos |
| **Titulación** | Grado en Ingeniería Informática y Tecnologías Virtuales, Universidad Loyola |
| **Autor** | Lucía Palomar Sánchez |
| **Año** | 2024 |
| **Herramientas** | MATLAB R2024a · Simulink · Simscape · Simscape Multibody · Simscape Electrical |

---

## Vídeos de la simulación

En la carpeta [`videos/`](videos) se encuentran tres grabaciones de la simulación en *Mechanics Explorer*:

- [simulacion1.mp4](videos/simulacion1.mp4)
- [simulacion2.mp4](videos/simulacion2.mp4)
- [simulacion3.mp4](videos/simulacion3.mp4)

## El mecanismo

El brazo está formado por una columna vertical de 100 cm y tres eslabones móviles de latón (8100 kg/m³):

| Eslabón | Forma | Medidas |
|---|---|---|
| 1 (verde) | Cilindro + barra horizontal | Cilindro r = 15 cm, h = 100 cm · barra 45 × 10 × 10 cm |
| 2 (amarillo) | Barra | 40 × 10 × 10 cm |
| 3 (naranja) | Barra | 35 × 10 × 10 cm |

Su cinemática queda definida por la siguiente tabla de Denavit-Hartenberg:

| Articulación | θ | d | a | α |
|---|---|---|---|---|
| 1 | 90° + q1 | 100 cm | 45 cm | 0° |
| 2 | q2 | 0 | 40 cm | −90° |
| 3 | q3 | 0 | 35 cm | 0° |

## Modelo de control

Cada articulación sigue su propia cadena de sensor, controlador y motor:

```
 Referencia ──►(+)──► PID ──► Saturación ──► Motor DC ──► Revolute Joint ──┐
               ▲−                            (V → par)                     │
               └──── Sensor (error sistemático + ruido + retardo) ◄────────┘
```

Las articulaciones se han modelado con bloques *Revolute Joint* con muelle y amortiguamiento internos. La primera tiene un amortiguamiento de 74 N·m/(deg/s) y giro libre de 360°; la segunda, un muelle de 10 N·m/deg y un amortiguamiento de 48 N·m/(deg/s); y la tercera, un amortiguamiento de 140 N·m/(deg/s). Además, las articulaciones 2 y 3 tienen límites de giro de ±165° para evitar que los eslabones choquen entre sí.

Los motores de corriente continua se han construido en Simscape con una fuente de tensión controlada, una resistencia de 6,8 Ω, una inductancia de 0,076 H, un convertidor electromecánico, una inercia de 0,048 kg·m², un amortiguador de 0,0038 N·m·s/rad y un sensor de par. Las constantes de los convertidores (330, 256 y 500 V·s/rad) se aumentaron respecto a los valores base para que los motores fueran capaces de mover los eslabones de latón.

Por su parte, los sensores de posición reproducen las imperfecciones de un sensor real. El de la articulación 1 añade ruido gaussiano de varianza 0,01; el de la articulación 2, un error sistemático de 0,025, ruido gaussiano y un retardo de primer orden de 0,14 s; y el de la articulación 3, ruido gaussiano y un retardo de primer orden de 0,32 s.

Por último, los controladores PID se ajustaron manualmente y van seguidos de una saturación que limita la tensión al voltaje máximo del motor (±9,4 V, multiplicado por 5 en la articulación 2, que soporta más carga):

| Articulación | P | I | D | Referencia |
|---|---|---|---|---|
| 1 | 1 | 0 | 0 | — |
| 2 | 1 | 0,1 | 0 | −50° |
| 3 | 1 | 0,002 | 2 | −80° |

La parte integral de la articulación 2 elimina el error en régimen permanente provocado por el muelle, mientras que la parte derivativa de la articulación 3 reduce la sobreoscilación. El modelo incluye también osciloscopios (*Scope*) para comparar la referencia con la posición medida de cada articulación.

## Cómo ejecutarlo

El modelo `brazo_robotico.slx` se abre con MATLAB R2024a o posterior, y requiere Simulink, Simscape, Simscape Multibody y Simscape Electrical. Al pulsar *Run* comienza la simulación, de 100 s de duración, y se abre *Mechanics Explorer* con la animación 3D del brazo. Desde los *Scope* de los controladores puede observarse cómo cada articulación alcanza su referencia.

## Estructura del repositorio

```
├── brazo_robotico.slx   # modelo Simulink/Simscape completo
└── videos/              # grabaciones de la simulación
```

## Historial

El repositorio conserva la versión entregada y una segunda versión, posterior, en la que se añadieron los osciloscopios para visualizar la referencia y la posición de cada articulación.

---

*Proyecto académico de la asignatura de Mecatrónica, Grado en Ingeniería Informática y Tecnologías Virtuales (Universidad Loyola).*
