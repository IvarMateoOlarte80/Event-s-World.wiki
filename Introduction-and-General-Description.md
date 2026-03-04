# Especificación de Requisitos de Software (ERS) - Gestor-Camp

## 1. Introducción

### 1.1 Propósito

El propósito de este documento es definir detalladamente los requisitos funcionales y no funcionales para "Gestor-Camp", una plataforma web integral orientada a la administración eficiente de campamentos y eventos logísticos. Este documento está dirigido al equipo de desarrollo, diseñadores y stakeholders para alinear las expectativas de construcción del producto.

### 1.2 Alcance del Producto

Gestor-Camp es una plataforma multiusuario y escalable. Centraliza la exploración, registro y logística completa de eventos de toda índole. Incluye un sistema de Billetera Virtual nativo (basado en un modelo Ledger) para gestionar cobros, pagos internos y retiros con comisiones, un módulo de soporte técnico, flujos dinámicos de inscripción y gestión de agendas, todo bajo una arquitectura robusta Orientada a Objetos y bases de datos relacionales.

## 2. Descripción General

### 2.1 Roles de Usuario y Permisos

El sistema empodera a todos los usuarios bajo un esquema de Control de Acceso Basado en Roles (RBAC) con vistas específicas y jerarquías:

1. **Super Admin (Equipo Central):**
* *Acceso:* Vista específica global de toda la plataforma.
* *Capacidades:* Gestión de eventos, auditoría de usuarios, administración del Buzón de Soporte, y procesamiento manual de las solicitudes de retiro de fondos (Payouts) verificando las comisiones aplicadas.


2. **Organizador (Creador del Evento):**
* *Acceso:* Vista de gestión interna para los eventos que ha creado.
* *Capacidades:* Control sobre la logística y definición de campos extra requeridos. Posee acceso exclusivo a la gestión del **Saldo del Evento** y es el único autorizado para solicitar el retiro de fondos, asumiendo las comisiones de la plataforma.


3. **Co-Administrador (Invitado):**
* *Acceso:* Vista de gestión interna para eventos a los que fue invitado.
* *Capacidades:* Apoyo en logística, cronogramas y división de equipos. **Restricción estricta:** No tiene acceso al "Saldo del Evento" ni puede solicitar retiros de fondos.


4. **Usuario Regular (Participante):**
* *Acceso:* Vista pública de exploración y panel "Mis Eventos".
* *Capacidades:* Búsqueda, inscripción a eventos y gestión de su **Saldo Personal (Billetera)** con capacidad de recarga.




## 4. Requisitos No Funcionales (RNF)

### RNF-01: Interfaz y Experiencia de Usuario (UI/UX)

* **RNF-01.1 (Estética y Framework):** Interfaz desarrollada en **Angular** combinada con **Tailwind CSS**. Deberá seguir el patrón "Glassmorphism".
* **RNF-01.2 (Diseño Adaptativo):** Obligatoriamente "Mobile First", asumiendo uso masivo en celulares, con Modo Oscuro nativo.

### RNF-02: Rendimiento y Arquitectura (Backend)

* **RNF-02.1 (Framework Estructural):** El backend se construirá utilizando **NestJS (Node.js)** con **TypeScript**.
* **RNF-02.2 (Paradigma Orientado a Objetos - OOP):** El desarrollo backend seguirá principios SOLID. Se utilizarán Clases, Interfaces y Herencia.
* **RNF-02.3 (Inyección de Dependencias Nativa):** Se aprovechará exclusivamente el contenedor de DI nativo de NestJS (`@Injectable()`) para desacoplar Controladores, Servicios y Repositorios.

### RNF-03: Modelado de Datos y Patrón Ledger (PostgreSQL)

* **RNF-03.1 (Base de Datos Relacional):** **PostgreSQL** será el motor principal. Se usarán columnas `JSONB` para almacenar las respuestas dinámicas de los usuarios a los "Campos Extras".
* **RNF-03.2 (Implementación Estricta del Patrón Ledger):** Queda estrictamente prohibido usar campos de `saldo` estáticos y mutables (ej. un simple `UPDATE saldo = saldo - X`). La arquitectura debe contemplar al menos tres entidades inmutables:
* `Accounts` (Las cuentas financieras de Usuarios, Eventos y la Plataforma misma).
* `Transactions` (El agrupador lógico de una operación, ej. "Inscripción al evento X").
* `Entries` (Los movimientos individuales de la transacción, registrando montos positivos y negativos).


* **RNF-03.3 (Cálculo de Saldos):** El saldo disponible de cualquier actor se obtendrá de forma dinámica (o mediante vistas materializadas) sumando todos sus `Entries` confirmados.

## 5. Restricciones Técnicas (Constraint Requirements)

1. **Consistencia Transaccional (ACID):** El proceso de "Pago Interno" o de "Cobro de Comisión" genera múltiples asientos contables (Entries). Toda la operación debe encapsularse en un `BEGIN` y `COMMIT` en PostgreSQL. Si una parte falla, se ejecuta un `ROLLBACK` total.
2. **Validación Exhaustiva:** La capa de Controladores en NestJS deberá sanitizar payloads reaccionando dinámicamente a la configuración de campos extra de cada evento.