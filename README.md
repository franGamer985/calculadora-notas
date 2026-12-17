# 📘 Calculadora de Notas

Calculadora web para estudiantes universitarios chilenos que permite calcular el **promedio final ponderado** de un ramo (escala **1,0 – 7,0**), saber si estás **aprobado**, **vas a examen** o **eximido**, y simular la **nota del examen** (NP 70% + Examen 30%).

Funciona directamente en el navegador, sin instalar nada. Todos los cambios que hagas en nombres, pesos y notas se reflejan al instante.

> 💡 Si estás viendo la página y no sabes cómo usarla, presiona el botón **"¿Cómo usar?"** en el encabezado para volver a esta guía.

---

## 🚀 Inicio rápido (3 pasos)

1. **Ajusta tus evaluaciones de cátedra**: escribe el nombre, el porcentaje (%) y la nota de cada evaluación en la sección **"Evaluaciones de Cátedra"**.
2. **Configura tu laboratorio** (si tu ramo tiene): activa **"Incluir Laboratorio"**, define cuánto vale cátedra vs laboratorio y mueve el deslizador con tu nota de laboratorio.
3. **Revisa tu resultado** en la columna derecha: ahí verás tu **Promedio Final Ponderado** y, justo debajo, la **Calculadora de Nota de Examen**.

---

## 🧩 Partes de la página

### 1. Reglas del Ramo y Metas

Define las notas con las que se consideran los estados del ramo:

- **Aprobación** (por defecto `4,0`): nota mínima para aprobar.
- **Eximición** (por defecto `5,0`): nota a partir de la cual quedas eximido del examen.

Puedes cambiar ambos valores según las reglas de tu universidad. La barra de progreso y las etiquetas de la tarjeta de resultado se actualizan automáticamente.

### 2. Incluir Laboratorio

El interruptor **"Incluir Laboratorio"** permite activar o desactivar el componente de laboratorio:

- **Activado**: el promedio final se reparte entre **Cátedra** y **Laboratorio** según los porcentajes de **"Ponderación Global"** (por defecto 70% y 30%, pero puedes cambiarlos).
- **Desactivado**: Cátedra pasa a valer el **100%** de la nota final y la sección de laboratorio se oculta.

Dentro de **Nota Final de Laboratorio** puedes escribir la nota directamente o mover el deslizador. Verás el aporte directo a la nota final (por ejemplo, `+1,20 pts`).

> ⚠️ Los porcentajes de **Cátedra** y **Laboratorio** siempre deben sumar 100%. Si cambias uno, el otro se ajusta automáticamente para mantener el total.

### 3. Evaluaciones de Cátedra

Aquí se listan las evaluaciones que componen la nota de cátedra. Por defecto vienen **Nota 1, Nota 2, Nota 3 y Nota 4** con nota `4,0`.

Por cada evaluación puedes:

- **Cambiar el nombre**: haz clic en el nombre y escribe el que quieras (por ejemplo, "Solemne 1", "Tarea 2", etc.).
- **Cambiar el porcentaje (Peso)**: escribe el porcentaje que representa dentro de la cátedra.
- **Cambiar la nota**: usa el deslizador o escribe el número en el recuadro de la derecha.
- **Eliminar la evaluación**: usa el ícono de basurero (solo disponible si queda más de una evaluación).
- **Agregar una nueva evaluación**: presiona **"+ Agregar evaluación"**.

La barra de validación muestra si las ponderaciones de cátedra suman **100%**:

- Si suman 100%, aparece en verde (**Completas**).
- Si no suman 100%, aparece en amarillo indicando cuánto falta o sobra, y verás el botón **"Normalizar al 100%"** para repartir los pesos proporcionalmente.

> 💡 Las notas se ajustan automáticamente a la escala chilena entre `1,0` y `7,0`.

### 4. Promedio Final Ponderado (columna derecha)

Esta tarjeta resume tu situación en el ramo:

- **Promedio exacto**: el resultado con dos decimales, calculado como la suma de los aportes de cátedra y laboratorio.
- **Redondeo (1 dec.)**: el promedio redondeado a un decimal, que es el que se usa para el estado y para la calculadora de examen.
- **Estado**: muestra **APROBADO / VA A EXAMEN** (ámbar), **¡EXIMIDO!** (verde) o **REPROBADO** (rojo), según las metas configuradas.
- **Barra de progreso**: indica visualmente qué tan cerca estás de la aprobación y la eximición.
- **Resumen**: muestra el **Promedio Cátedra** con sus puntos y la **Nota Laboratorio** con sus puntos.

### 5. Calculadora de Nota de Examen

Está integrada debajo del promedio final y usa la fórmula:

```text
Nota final del ramo = NP × 70% + Nota del examen × 30%
```

Donde **NP** es el promedio final ponderado de la calculadora principal.

- El campo **NP** se sincroniza automáticamente con tu **promedio final redondeado a 1 decimal**. Si lo editas manualmente, dejará de sincronizarse; el botón **"Usar promedio actual"** lo vuelve a vincular.
- Escribe o desliza la **Nota del examen** para simular distintos escenarios.
- El recuadro **Nota final del ramo** muestra la nota final **redondeada a 1 decimal** y, al costado, el **cálculo exacto**, junto con el estado **APROBADO / REPROBADO / EXIMIDO**.
- La sección **"Para aprobar (4,0)"** calcula la nota mínima que necesitas en el examen para aprobar (considerando el redondeo a 1 decimal). Si ya te alcanza, aparece **"Asegurado"**; si es mayor que 7,0, aparece **"Imposible"**.

### 6. Modo oscuro / día

En el encabezado, el botón **"Modo oscuro" / "Modo día"** cambia la apariencia de toda la página (incluida la calculadora de examen). La preferencia queda guardada en el navegador para la próxima vez que entres.

### 7. Restablecer valores

El botón **"Restablecer valores"** vuelve a la configuración inicial:

- Metas: aprobación `4,0` y eximición `5,0`.
- Laboratorio activado, Cátedra 70% / Laboratorio 30%, nota de laboratorio `4,0`.
- Evaluaciones: Nota 1 (25%), Nota 2 (30%), Nota 3 (30%) y Nota 4 (15%), todas con nota `4,0`.
- Calculadora de examen: NP sincronizado y nota de examen `4,0`.

---

## 📝 Ejemplo paso a paso

Supongamos que tu ramo tiene:

- Cátedra 70% (Nota 1: 25%, Nota 2: 30%, Nota 3: 30%, Nota 4: 15%)
- Laboratorio 30%

1. Mantén los porcentajes por defecto si coinciden con tu ramo (25 + 30 + 30 + 15 = 100%).
2. Escribe tus notas reales en cada evaluación de cátedra.
3. Activa **"Incluir Laboratorio"** y escribe tu nota de laboratorio.
4. Mira el **Promedio Final Ponderado** en la tarjeta superior derecha.
5. Si el estado es **"VA A EXAMEN"**, usa la **Calculadora de Nota de Examen** que está justo debajo:
   - El **NP** ya viene con tu promedio redondeado a 1 decimal.
   - Mueve el deslizador de **Nota del examen** para ver qué nota final obtendrías.
   - Revisa **"Para aprobar (4,0)"** para saber cuánto necesitas como mínimo en el examen.

---

## 📐 Detalles del cálculo y redondeo

- **Promedio de cátedra** = suma de `nota × peso` de cada evaluación, dividida por la suma total de pesos de cátedra. Si los pesos suman 100%, es el promedio ponderado normal.
- **Promedio final** = `Promedio de cátedra × % Cátedra + Nota de laboratorio × % Laboratorio` (si el laboratorio está activo).
- **Redondeo a 1 decimal**: el promedio final se muestra con 2 decimales como cálculo exacto y se redondea a 1 decimal para determinar el estado y el NP del examen.
- **Examen**: la nota final del ramo se calcula como `NP × 0,7 + Examen × 0,3`, se muestra su valor exacto con 2 decimales y se redondea a 1 decimal para determinar si apruebas, repruebas o te eximes.
- Para aprobar con nota final `4,0`, basta con un cálculo exacto de `3,95` o superior, ya que se redondea a `4,0`.

---

## ❓ Preguntas frecuentes

**¿Mis datos se guardan?**  
No. Las notas y pesos que escribes viven solo en la página mientras la tienes abierta. Solo se guarda tu preferencia de modo oscuro/día.

**¿Puedo usar la calculadora en el celular?**  
Sí. En pantallas pequeñas las secciones se apilan en una sola columna y todo sigue funcionando.

**¿Por qué no aparece la columna derecha fija en pantallas pequeñas?**  
En pantallas angostas (menos de 1024 px) el diseño pasa a una sola columna para que los controles sean cómodos de usar; el resultado queda al final del contenido.

**¿Necesito internet?**  
La página usa Tailwind CSS y la fuente Inter desde CDN, por lo que necesitas conexión para que se vea con su estilo completo.

---

## 🛠️ Cómo usarla localmente

1. Descarga o clona el repositorio:
   ```bash
   git clone git@github.com:franGamer985/calculadora-notas.git
   ```
2. Abre `index.html` en tu navegador (doble clic o arrástralo a una pestaña).

---

## 📄 Estructura del proyecto

```text
calculadora-notas/
├── index.html       # Toda la aplicación (HTML, estilos y lógica)
├── README.md        # Esta guía de uso
└── assets/          # Recursos estáticos (favicon, iconos)
    ├── favicon.svg
    ├── favicon-16.png
    ├── favicon-32.png
    └── apple-touch-icon.png
```
