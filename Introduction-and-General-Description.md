# Especificación de Requisitos de Software (ERS) - Gestor-Camp

## 1. Introducción

### 1.1 Propósito

El propósito de este documento es definir detalladamente los requisitos funcionales y no funcionales para "Gestor-Camp", una plataforma web integral orientada a la administración eficiente de campamentos y eventos logísticos. Este documento está dirigido al equipo de desarrollo, diseñadores y stakeholders para alinear las expectativas de construcción del producto.

### 1.2 Alcance del Producto

Gestor-Camp es una plataforma multiusuario y escalable. Centraliza la exploración, registro y logística completa de eventos de toda índole. Permite que cualquier usuario busque e inscriba en eventos por ubicación, y además empodera a cualquier persona a crear y administrar sus propios eventos. Incluye un sistema de Billetera Virtual nativo para gestionar cobros y pagos internamente, un módulo de soporte técnico, flujos dinámicos de inscripción, división por equipos, y gestión de agendas, todo bajo una arquitectura robusta Orientada a Objetos.

## 2. Descripción General

### 2.1 Roles de Usuario y Permisos

El sistema empodera a todos los usuarios, democratizando la creación de eventos bajo un esquema de Control de Acceso Basado en Roles (RBAC) con vistas específicas y jerarquías:

1. **Super Admin (Equipo Central):**
* *Acceso:* Vista específica global de toda la plataforma.
* *Capacidades:* Gestión de eventos, auditoría de usuarios, estadísticas globales, administración del Buzón de Soporte, y procesamiento manual de las solicitudes de retiro de fondos (Payouts) de los organizadores.


2. **Organizador (Creador del Evento):**
* *Acceso:* Vista de gestión interna para los eventos que ha creado.
* *Capacidades:* Control total sobre la logística, edición de cupos, definición de campos extra requeridos. Posee acceso exclusivo a la gestión del **Saldo del Evento** y es el único autorizado para solicitar el retiro de fondos de dicho evento.


3. **Co-Administrador (Invitado):**
* *Acceso:* Vista de gestión interna para eventos a los que fue invitado.
* *Capacidades:* Apoyo en logística, cronogramas y división de equipos. **Restricción estricta:** No tiene acceso al "Saldo del Evento" ni puede solicitar retiros de fondos.


4. **Usuario Regular (Participante):**
* *Acceso:* Vista pública de exploración y panel "Mis Eventos".
* *Capacidades:* Búsqueda, inscripción a eventos, gestión de su **Saldo Personal (Billetera)** con capacidad de recarga para pagar inscripciones rápidamente.



## 3. Requisitos Funcionales (RF)

### Módulo 1: Autenticación, Registro y Perfil

* **RF-01.1 (Registro Base):** La cuenta principal en la plataforma se creará solicitando: Correo Electrónico (Email), Contraseña, Nombre Completo, Fecha de Nacimiento y un Username único.
* **RF-01.2 (Seguridad):** Autenticación mediante JSON Web Tokens (JWT). Contraseñas cifradas con algoritmos fuertes (`bcrypt` mínimo de 10 iteraciones).

### Módulo 2: Billeteras Virtuales y Transacciones

* **RF-02.1 (Saldo Personal del Usuario):** Todo usuario tendrá una Billetera Virtual personal. Podrá recargar este saldo a través de la pasarela de pagos integrada (ej. Libélula), utilizando métodos locales como QR Simple o Tarjetas de Débito/Crédito.
* **RF-02.2 (Saldo Específico del Evento):** Al crear un evento de pago, se generará una sub-cuenta (Ledger) aislada para ese evento. Este saldo no se mezcla con el saldo personal del creador.
* **RF-02.3 (Flujo de Pago Interno):** Al inscribirse en un evento de pago, el costo se debitará automáticamente del "Saldo Personal" del participante y se acreditará inmediatamente en el "Saldo del Evento".
* **RF-02.4 (Retiro de Fondos "Just-in-Time"):** El Organizador (Creador) podrá solicitar la liquidación del "Saldo del Evento". Al hacer clic en "Retirar", el sistema le exigirá en ese instante que suba una imagen de un Código QR bancario válido por el monto exacto solicitado.
* **RF-02.5 (Procesamiento de Retiros):** La solicitud de retiro pasará a un estado "Pendiente". El equipo de Super Admins visualizará el QR subido en su dashboard, realizará el pago manualmente desde las cuentas de la plataforma, y marcará la solicitud como "Completada", descontando el saldo del evento.

### Módulo 3: Creación y Configuración del Evento (Organizador)

* **RF-03.1 (Creación y Localización):** Cualquier usuario puede crear un evento estableciendo obligatoriamente un País, Ciudad, fechas y horas. Deberá definir si el evento es gratuito o de pago.
* **RF-03.2 (Campos Extras a la Carta):** El Organizador podrá activar interruptores (Toggles) para exigir datos específicos en la inscripción (ej. Tipo de Sangre, Cédula de Identidad, etc.).
* **RF-03.3 (Co-Administración por Enlace):** El Creador generará un link encriptado para invitar a Co-Administradores, otorgándoles permisos logísticos pero bloqueando el acceso financiero.

### Módulo 4: Exploración e Inscripción de Eventos

* **RF-04.1 (Buscador Geográfico):** Listado dinámico de eventos públicos con filtros visuales por País y Ciudad.
* **RF-04.2 (Flujo de Inscripción Inteligente):** Al unirse, el sistema evaluará si el usuario tiene Saldo Personal suficiente (si es de pago) y si ha llenado los Campos Extras requeridos. Si cumple ambos, la inscripción es instantánea.

### Módulo 5: Herramientas Logísticas del Evento

* **RF-05.1 (Gestor de Presupuesto Interno):** Módulo contable (Ingresos vs Egresos) para registrar gastos operativos del campamento, alimentado conceptualmente por el Saldo del Evento recaudado.
* **RF-05.2 (Divisor de Equipos y Cronograma):** Herramientas para distribuir a los participantes inscritos en facciones (manual, aleatorio o por edades) y generación de agenda horaria compartida.

## 4. Requisitos No Funcionales (RNF)

### RNF-01: Interfaz y Experiencia de Usuario (UI/UX)

* **RNF-01.1 (Estética y Framework):** Interfaz desarrollada en **Angular** combinada con **Tailwind CSS**. Deberá seguir el patrón "Glassmorphism" con micro-interacciones interactivas.
* **RNF-01.2 (Diseño Adaptativo):** Obligatoriamente "Mobile First", asumiendo uso masivo en celulares durante los eventos, con Modo Oscuro nativo.

### RNF-02: Rendimiento y Optimización

* **RNF-02.1 (Componentes Reactivos):** Uso intensivo de `ReactiveForms` en Angular para el manejo eficiente de las validaciones de los "Campos Extras a la Carta", evitando renders innecesarios.

### RNF-03: Arquitectura, Código y Patrones de Desarrollo (Backend)

* **RNF-03.1 (Framework Estructural):** El backend se construirá utilizando **NestJS (Node.js)** con **TypeScript**, asegurando una arquitectura modular empresarial.
* **RNF-03.2 (Paradigma Orientado a Objetos - OOP):** Todo el desarrollo backend seguirá los principios SOLID de la Programación Orientada a Objetos. Se utilizarán Clases, Interfaces y Herencia donde aplique lógicamente en el dominio del problema.
* **RNF-03.3 (Inyección de Dependencias Nativa):** Se aprovechará exclusivamente el contenedor de Inyección de Dependencias (DI) nativo de NestJS (`@Injectable()`) para desacoplar Controladores, Servicios y Repositorios. No se permiten instanciaciones directas (importaciones acopladas con `new`).
* **RNF-03.4 (Patrón Ledger para Finanzas):** Los saldos de usuarios y eventos **no** se almacenarán como valores estáticos mutables. Se implementará una tabla inmutable de `Transacciones` (doble entrada) para calcular los saldos dinámicamente, garantizando precisión financiera y trazabilidad.

### RNF-04: Modelado de Datos y Tecnologías

* **Frontend:** Angular + TypeScript + TailwindCSS.
* **Backend:** NestJS (Node.js) + TypeScript.
* **Base de Datos Relacional:** **PostgreSQL**. Se utilizará su capacidad relacional para asegurar la integridad de las transacciones financieras (ACID), y sus columnas de tipo `JSONB` para almacenar las respuestas de los "Campos Extras" dinámicos de los participantes.
* **Pasarela de Pagos (Recargas):** Integración API RESTful con Libélula (o similar) mediante Webhooks seguros.

## 5. Restricciones Técnicas (Constraint Requirements)

1. **Consistencia Transaccional (ACID):** El proceso de "Pago Interno" (descontar saldo al usuario y sumarlo al evento) debe encapsularse en una única Transacción de Base de Datos en PostgreSQL. Si alguna parte del proceso falla, debe ejecutarse un *Rollback* automático para evitar pérdida o creación de dinero fantasma.
2. **Validación Exhaustiva:** La capa de Controladores en NestJS deberá utilizar *Pipes* y librerías como `class-validator` para sanitizar payloads, reaccionando dinámicamente a la configuración particular de campos extra de cada evento.
