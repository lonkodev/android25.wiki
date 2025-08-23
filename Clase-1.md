# PROGRAMACIÓN ANDROID (IEI-093)

## ¿Quién soy?
**Giovanni Cáceres R.** — [gcaceres6@santotomas.cl](mailto:GCACERES6@SANTOTOMAS.CL)  
**Ing. en Informática** · **Analista Programador Computacional**  
**Experiencia:** 20+ años en desarrollo de software y gestión de proyectos.  
**Actualidad laboral:** Encargado Informática DAEM Doñihue · Developer SOFNET · DevOps · Municipalidad de Doñihue.  

En su trayectoria ha trabajado en procesos logísticos de **salud, educación y municipalidades**. Actualmente lidera el área de informática del DAEM de Doñihue, entregando soporte técnico a colegios y jardines y coordinando el equipo de programadores municipales. Ha desarrollado y mantenido **proyectos web**, **automatizaciones**, **apps** y **soporte técnico** orientado a mejorar procesos.

---

## Objetivo de la asignatura
Desarrollar **aplicaciones móviles** para Android utilizando lenguajes y herramientas actuales.  
- Aplicarán habilidades de **resolución de problemas** y **responsabilidad ética**.  
- Integrarán competencias de **empleabilidad** y **sello valórico** institucional (perseverancia, compromiso y trabajo bien hecho).

---

## Importancia de la asignatura
- **Android** es el sistema operativo móvil más utilizado a nivel mundial.  
- Desarrollar apps móviles es **altamente demandado** por la industria.  
- Permite aplicar **POO en Java** en un contexto real.  
- Favorece la empleabilidad integrando tecnologías actuales:
  - **SQLite**
  - **Firebase**
  - **Servicios TCP/IP (MQTT)**
- Conecta teoría y práctica mediante **proyectos reales** en laboratorio.

---

## Competencias a desarrollar
### Técnicas / Específicas
- Comprender fundamentos del **desarrollo Android**.  
- Aplicar **POO en Java**.  
- Implementar **interfaces de usuario** eficaces y usables.  
- Integrar **bases de datos** (SQLite, Firebase).  
- Consumir **servicios externos** y **protocolos** (TCP/IP, MQTT).  
- Incorporar **seguridad** y **buenas prácticas** de desarrollo.

### Transversales / Empleabilidad
- Resolver problemas de forma **eficaz y eficiente**.  
- **Comunicar** resultados y **argumentar** decisiones técnicas.  
- **Colaborar** con control de versiones (**Git / GitHub**).

### Sello Valórico
- **Perseverancia** y **responsabilidad** con los compromisos.  
- Asegurar un **trabajo bien hecho** en contextos académicos y laborales.

---

## Metodología de la asignatura
**Aprendizaje Basado en Problemas (ABP).**  
- Cada clase parte de un **problema o situación real**.  
- El estudiante **investiga, diseña y prueba** soluciones.  
- Promueve **autonomía, análisis crítico y aplicación práctica**.

**Estrategias en aula y laboratorio**  
- Talleres prácticos con **Android Studio**.  
- Uso constante de **GitHub** y control de versiones.  
- Trabajo **individual y grupal** con énfasis en colaboración.

---

## Evaluación y ponderación
- **Proceso Evaluativo (70%)**
  - Estudio de caso → **10%**
  - Prototipo de App → **15%**
  - Informe de pruebas y detección → **20%**
  - Conexión a Base de Datos (SQLite) → **25%**
  - Proyecto de App (unidad final) → **30%**
- **Examen Final (30%)**
  - **Proyecto de App + Informe de pruebas**  
  - Evidencia de aplicación de conocimientos y buenas prácticas

---

## Unidades y contenidos del curso
### Unidad I — Fundamentos y Desarrollo de Apps Simples (**20 h**)
- Arquitectura de Android y **ciclo de vida** de Activities.  
- Creación de **interfaces básicas** (layouts, widgets, containers).  
- Manejo de **eventos** y **validaciones** iniciales.

### Unidad II — Diseño y Programación de Apps Complejas (**28 h**)
- Comunicación entre **Activities**, **Intents** y **Threads**.  
- Uso de **sensores**, **GPS**, **mapas** y **multimedia**.  
- **Seguridad** en aplicaciones (tests, buenas prácticas).  
- Manejo de **SQLite** y consultas **CRUD**.

### Unidad III — Integración de Componentes de Software (**24 h**)
- Conexión a **Firebase** (autenticación, notificaciones, storage).  
- Integración de **servicios TCP/IP (MQTT)**.  
- **Proyecto final** de aplicación Android.

---

## Infraestructura y recursos
- Laboratorio de informática con **internet**.  
- **Software requerido**:
  - **JDK 8+**
  - **Android Studio**
  - **SQLite**
  - **Firebase**
  - **Git y GitHub**
- **Herramientas complementarias**:
  - **JUnit** (pruebas)
  - **Emuladores de Android**
  - **Dispositivos Android** (cuando sea posible)

---

## Introducción a Android Studio — Partes clave del IDE
- **Activity** → componente principal de la interfaz (pantallas).  
- **Layout** → estructura visual (botones, textos, contenedores).  
- **Manifest (AndroidManifest.xml)** → permisos, Activities y config.  
- **Gradle** → construcción y dependencias del proyecto.  
- **Logcat** → depuración y registro de errores.  
- **Emulador / Dispositivo físico** → pruebas en tiempo real.

---

## Ejemplos

### `MainActivity.java`
```java
package com.example.prueba;

import android.os.Bundle;
import android.widget.Button;
import android.widget.Toast;

import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private Button btn_prueba;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        EdgeToEdge.enable(this);
        setContentView(R.layout.activity_main);

        btn_prueba = findViewById(R.id.btn_prueba);

        Toast.makeText(this, "Hola Mundo", Toast.LENGTH_SHORT).show();

        btn_prueba.setOnClickListener(v ->
            Toast.makeText(this, "Hola", Toast.LENGTH_SHORT).show()
        );
    }
}

```
### `activity_main.xml`
```xml
    <Button
        android:id="@+id/btn_prueba"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="prueba"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintVertical_bias="0.171" />
```

## Presentación

Revisa la presentación completa aquí: [clase 1.pdf](https://github.com/user-attachments/files/21953559/clase.1.pdf)

## Pantallazos
<img width="248" height="498" alt="Captura de pantalla 2025-08-23 a la(s) 7 10 53 p m" src="https://github.com/user-attachments/assets/ddb5222f-f1c3-487a-9dc6-67df5f7a7359" />
<img width="231" height="451" alt="Captura de pantalla 2025-08-23 a la(s) 7 11 42 p m" src="https://github.com/user-attachments/assets/fa79a0de-69b6-4204-b7fb-0ffdc40fb003" />