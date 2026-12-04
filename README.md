# VetCare — Clínica Veterinaria “Huellitas”

> **Sistema web de gestión de citas y pacientes para la clínica veterinaria “Huellitas”.**  
> Prototipo web estático navegable desarrollado con **HTML5 semántico** y **CSS3 puro**.

---

## 📋 Información Académica

* **Institución:** Escuela Politécnica Nacional (EPN)
* **Facultad:** Facultad de Ingeniería de Sistemas
* **Materia:** Aplicaciones Web (GR2SW)
* **Docente:** Ing. Carlos Iñiguez
* **Fecha de Entrega:** 18 de noviembre de 2026

### 👥 Integrantes del Equipo

Responsables según la priorización de casos de uso del Documento de Visión.

| Integrante | Responsabilidad principal | Casos de Uso |
| :--- | :--- | :--- |
| **Luis Diaz** | Acceso al sistema y módulo de propietarios | CU-01, CU-02 |
| **Jorge Revelo** | Mascotas, citas, disponibilidad de turnos y catálogo de servicios | CU-03, CU-04, CU-05, CU-13, CU-14 |
| **Mayerli Chavez** | Agenda del veterinario, atención médica e historia clínica | CU-06, CU-07, CU-08 |
| **Anderson Pilataxi** | Administración del personal, servicios y bitácora de auditoría | CU-09, CU-10, CU-11, CU-12 |

---

## 🎯 Problema y Objetivo

### Situación actual
La clínica veterinaria **Huellitas**, ubicada en **Quito**, atiende un promedio de **40 mascotas diarias** con **tres veterinarios y una recepcionista**. La gestión de citas por teléfono y en cuadernos, y la información clínica en registros físicos, generan datos duplicados o incompletos, problemas para organizar las citas y dificultades para consultar el historial clínico.

### Objetivo del sistema
Diseñar y presentar una **interfaz web navegable** que modele de forma centralizada los procesos de atención veterinaria de la clínica, validando las entradas mediante formularios **HTML5 nativos** y estilos con **CSS3 puro** (Flexbox, Grid y diseño adaptable).

> **Alcance académico:** Esta versión no usa backend, base de datos ni JavaScript. Las operaciones de registro, consulta, edición, baja y alta, el inicio de sesión y las transiciones se representan con páginas enlazadas, ventanas modales (`:target` con `iframe`), filtros con `:has()` y datos de ejemplo.

---

## 🔐 Control de Acceso y Simulación de Roles (CU-01)

El prototipo simula el acceso al sistema desde `index.html`:
* Valida los campos obligatorios de correo (`type="email"` con `pattern`) y contraseña (`type="password"`).
* El grupo **“Selecciona tu rol”** (Recepcionista, Veterinario o Administrador) no tiene ningún rol marcado por defecto. Mientras no se elige uno, el botón aparece deshabilitado con el texto **“Selecciona un rol para ingresar”**.
* Según el rol elegido, **“Ingresar al sistema”** abre:
  * 🟢 **Recepcionista:** `pages/recepcionista/propietario/propietario_listado.html`
  * 🟣 **Veterinario:** `pages/veterinario/veterinario-agenda-lista.html`
  * 🟠 **Administrador:** `pages/administrador/servicio/servicio_listar.html`
* Todas las pantallas internas tienen el enlace **Cerrar sesión**, que vuelve a `index.html`.

> La selección de rol es provisional. En la versión final, el sistema identificará el rol a partir del correo y la contraseña.

---

## 📦 Cobertura de Casos de Uso

El prototipo cubre los **14 casos de uso** definidos en el Documento de Visión v0.9:

| ID | Caso de Uso | Actor | Pantallas | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **CU-01** | Iniciar sesión | Todos | `index.html` | ✅ Conforme |
| **CU-02** | Gestionar propietarios | Recepcionista | `pages/recepcionista/propietario/` (listado, registrar, detalle, editar, dar de baja, dar de alta) | ✅ Conforme |
| **CU-03** | Gestionar mascotas | Recepcionista | `pages/recepcionista/mascota/` (listar, registrar, detalle, editar, dar de baja, dar de alta) | ✅ Conforme |
| **CU-04** | Agendar cita | Recepcionista | `pages/recepcionista/cita/cita_nueva.html` | ✅ Conforme |
| **CU-05** | Gestionar citas | Recepcionista | `pages/recepcionista/cita/` (listar, detalle, reprogramar, cancelar) | ✅ Conforme |
| **CU-06** | Consultar agenda del día | Veterinario | `pages/veterinario/veterinario-agenda-lista.html`<br>`veterinario-detalle-cita.html` | ✅ Conforme |
| **CU-07** | Registrar atención médica | Veterinario | `pages/veterinario/veterinario-registrar-atencion.html`<br>`veterinario-atencion-confirmar.html` | ✅ Conforme |
| **CU-08** | Consultar historia clínica | Veterinario | `pages/veterinario/veterinario-historial-clinico.html`<br>`veterinario-historia-clinica-detalle.html`<br>`veterinario-atencion-detalle.html` | ✅ Conforme |
| **CU-09** | Gestionar veterinarios | Administrador | `pages/administrador/veterinario/` (listar, registrar, detalle, editar, dar de baja, dar de alta) | ✅ Conforme |
| **CU-10** | Gestionar servicios | Administrador | `pages/administrador/servicio/` (listar, registrar, detalle, editar, dar de baja, dar de alta) | ✅ Conforme |
| **CU-11** | Gestionar recepcionistas | Administrador | `pages/administrador/recepcionista/` (listar, registrar, detalle, editar, dar de baja, dar de alta) | ✅ Conforme |
| **CU-12** | Consultar bitácora de auditoría | Administrador | `pages/administrador/auditoria/` (listado con filtros y detalle) | ✅ Conforme |
| **CU-13** | Consultar catálogo de servicios | Recepcionista | `pages/recepcionista/servicios/servicio_listar.html` | ✅ Conforme |
| **CU-14** | Consultar disponibilidad de turnos | Recepcionista | `pages/recepcionista/cita/cita_listar.html#disponibilidad` | ✅ Conforme |

### Dar de alta (CU-02, CU-03, CU-09, CU-10 y CU-11)

Cada listado tiene el filtro **Estado** (Activo / Inactivo). Por defecto muestra los registros en estado Activo. Al elegir **Inactivo** se muestran los registros dados de baja con la acción **“Dar de alta”**, que abre la pantalla `*_dar_alta.html` con el campo **Motivo de alta** y los botones **“Confirmar alta”** y **“Cancelar”**. El filtro funciona solo con CSS (`:has()` sobre el `select`).

---

## 📂 Estructura del Repositorio

```text
VetCare/
├── index.html                               # Inicio de sesión (CU-01)
├── README.md                                # Documentación general del proyecto
├── css/
│   ├── estilos.css                          # Hoja de estilos global (variables, layout, botones, modales, filtro de estado)
│   ├── guia-estilos.html                    # Guía de componentes y tokens de diseño
│   └── paginas/
│       ├── administrador.css                # Estilos del área de administración
│       ├── cita.css                         # Estilos de gestión de citas y turnos
│       ├── login.css                        # Estilos de la pantalla de acceso
│       ├── propietario.css                  # Estilos del módulo de propietarios
│       ├── recepcionista.css                # Estilos generales del área de recepción
│       └── veterinario.css                  # Estilos de agenda, atención e historia clínica
├── docs/
│   ├── VetCare_documento_GR04.pdf           # Documento de Visión y especificación de casos de uso
│   ├── Mapa_navegacion.mmd                  # Mapa navegacional de las pantallas (Mermaid)
│   └── casos_de_uso/
│       ├── diagrama_casos_de_uso.puml       # Diagrama de casos de uso (PlantUML / UML 2.5)
│       └── diagrama_casos_de_uso.mmd        # Diagrama de casos de uso (Mermaid)
└── pages/
    ├── administrador/                       # Área de Administración
    │   ├── auditoria/                       # CU-12
    │   │   ├── auditoria_detalle.html
    │   │   └── auditoria_listar.html
    │   ├── recepcionista/                   # CU-11
    │   │   ├── recepcionista_dar_alta.html
    │   │   ├── recepcionista_dar_baja.html
    │   │   ├── recepcionista_detalle.html
    │   │   ├── recepcionista_editar.html
    │   │   ├── recepcionista_listar.html
    │   │   └── recepcionista_registrar.html
    │   ├── servicio/                        # CU-10
    │   │   ├── servicio_dar_alta.html
    │   │   ├── servicio_dar_baja.html
    │   │   ├── servicio_detalle.html
    │   │   ├── servicio_editar.html
    │   │   ├── servicio_listar.html
    │   │   └── servicio_registrar.html
    │   └── veterinario/                     # CU-09
    │       ├── veterinario_dar_alta.html
    │       ├── veterinario_dar_baja.html
    │       ├── veterinario_detalle.html
    │       ├── veterinario_editar.html
    │       ├── veterinario_listar.html
    │       └── veterinario_registrar.html
    ├── recepcionista/                       # Área de Recepción
    │   ├── cita/                            # CU-04, CU-05 y CU-14
    │   │   ├── cita_dar_baja.html           # Cancelar cita
    │   │   ├── cita_detalle.html
    │   │   ├── cita_listar.html             # Listado de citas y sección “Disponibilidad de turnos”
    │   │   ├── cita_nueva.html              # Agendar cita
    │   │   └── cita_reprogramar.html
    │   ├── mascota/                         # CU-03
    │   │   ├── mascota_dar_alta.html
    │   │   ├── mascota_dar_baja.html
    │   │   ├── mascota_detalle.html
    │   │   ├── mascota_editar.html
    │   │   ├── mascota_listar.html
    │   │   └── mascota_registrar.html
    │   ├── propietario/                     # CU-02
    │   │   ├── propietario_dar_alta.html
    │   │   ├── propietario_dar_baja.html
    │   │   ├── propietario_detalle.html
    │   │   ├── propietario_editar.html
    │   │   ├── propietario_listado.html
    │   │   └── propietario_registrar.html
    │   └── servicios/                       # CU-13
    │       └── servicio_listar.html         # Catálogo de servicios (solo consulta)
    └── veterinario/                         # Área Clínica: CU-06, CU-07 y CU-08
        ├── veterinario-agenda-lista.html    # Agenda del día
        ├── veterinario-atencion-confirmar.html
        ├── veterinario-atencion-detalle.html
        ├── veterinario-detalle-cita.html
        ├── veterinario-historia-clinica-detalle.html
        ├── veterinario-historial-clinico.html
        └── veterinario-registrar-atencion.html
```

---

## 📊 Diagramas del Sistema (UML 2.5 y Mermaid)

Los diagramas se encuentran en la carpeta `docs/`:

1. **Diagrama de casos de uso (UML 2.5 en PlantUML):** [`docs/casos_de_uso/diagrama_casos_de_uso.puml`](./docs/casos_de_uso/diagrama_casos_de_uso.puml)
   * Casos de uso agrupados por módulos dentro del límite del sistema, con los actores Recepcionista, Veterinario y Administrador, que heredan de Empleado.
   * Relaciones: `<<include>>` (CU-04 consulta la disponibilidad de turnos de CU-14) y `<<extend>>` (CU-07 es una acción opcional desde la agenda de CU-06).
2. **Diagrama de casos de uso (Mermaid):** [`docs/casos_de_uso/diagrama_casos_de_uso.mmd`](./docs/casos_de_uso/diagrama_casos_de_uso.mmd)
   * Versión visual renderizable directamente en GitHub o en Mermaid Live.
3. **Mapa navegacional:** [`docs/Mapa_navegacion.mmd`](./docs/Mapa_navegacion.mmd)
   * Muestra todas las pantallas y sus transiciones: barra de navegación, formularios, ventanas modales, dar de baja, dar de alta, retornos y cierre de sesión.
   * Colores por rol: azul (inicio de sesión), verde (Recepcionista), morado (Veterinario) y naranja (Administrador).

---

## ⚙️ Reglas de Negocio y Validaciones HTML5

* **Propietarios:** cédula de 10 dígitos numéricos (`pattern="[0-9]{10}"`), número de teléfono de celular de 10 dígitos que inicia con `09` (`pattern="09[0-9]{8}"`), nombres y apellidos solo con letras y espacios (`minlength="2" maxlength="50"`).
* **Mascotas:** especie Perro, Gato, Ave, Roedor u Otro (con “Especifique la especie” obligatorio si es Otro), peso entre 0.1 y 120 kg (`step="0.1"`), fecha de nacimiento no futura y N.º HC de solo lectura (`readonly`), con formato `HC-0001`.
* **Citas y turnos:** de lunes a sábado, de 08:00 a 18:00, en bloques de 30 minutos (`step="1800"`, último turno a las 17:30). Fechas hasta 6 meses a futuro. Toda cita nueva se registra en estado `Programada`. A las 23:59 del día de la cita, las citas que siguen en estado `Programada` pasan a `No asistió`.
* **Cancelar y reprogramar:** solo citas en estado `Programada` con al menos 24 horas de anticipación, y con un motivo obligatorio de 10 a 200 caracteres.
* **Dar de baja:** baja lógica (el registro pasa a estado Inactivo, no se elimina) con motivo obligatorio de 10 a 200 caracteres. No se permite dar de baja a un propietario con mascotas activas o citas programadas, ni a una mascota, veterinario o servicio con citas programadas.
* **Dar de alta:** solo para registros en estado Inactivo, con motivo obligatorio de 10 a 200 caracteres. Una mascota solo se puede dar de alta si su propietario está en estado Activo. Al dar de alta a un veterinario o una recepcionista, su cuenta de acceso vuelve a quedar habilitada.
* **Servicios:** precio en dólares estadounidenses (USD) mayor a cero y hasta USD 1000, con dos decimales (`step="0.01"`).
* **Bitácora de auditoría:** registra las acciones Registrar, Editar, Reprogramar, Cancelar, Dar de baja, Dar de alta y Marcar No asistió, con fecha, hora, usuario, rol y, cuando corresponde, el motivo.

---

## 🚀 Ejecución y Visualización Local

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/JorgeR47/VetCare.git
   ```
2. Abrir el archivo `index.html` directamente en **Google Chrome** o **Mozilla Firefox**.
3. Para ver o exportar los diagramas `.mmd`, abrirlos en un editor con soporte para Mermaid (por ejemplo, VS Code con la extensión *Markdown Preview Mermaid Support*) o copiar su contenido en [Mermaid Live Editor](https://mermaid.live/).
