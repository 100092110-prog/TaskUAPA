# TaskUAPA - Gestor de Tareas Académicas

## Objetivo del Sistema
TaskUAPA es un sistema de gestión académica diseñado para optimizar la organización, seguimiento y entrega de asignaciones escolares para los estudiantes y docentes de la Universidad Abierta para Adultos (UAPA).

## Problema que Resuelve
Resuelve la desorganización en el control de asignaciones, la falta de visibilidad en el estado de cumplimiento de tareas técnicas y la dispersión de entregables durante el trimestre académico.

## Funcionalidades Principales
- Registro y gestión de tareas académicas con prioridades (P0, P1, P2).
- Tablero Kanban interactivo para control visual del estado de las asignaciones.
- Módulo de autenticación segura de usuarios mediante tokens JWT.
- Generación de reportes de avance y trazabilidad de entregables.

## Arquitectura Seleccionada
Arquitectura por capas bajo el patrón Cliente-Servidor y MVC:
- Capa de Presentación: Frontend UI desacoplado.
- Capa de Negocio: Backend API REST con validación de reglas de negocio.
- Capa de Datos: Persistencia estructurada en PostgreSQL.

## Herramientas Utilizadas
- Gestión de Proyecto: GitHub Projects (Kanban), GitHub Issues.
- Modelado: Visual Paradigm Online (Diagrama de Componentes UML).
- Control de Versiones: Git / GitHub.
- Base de Datos: PostgreSQL.

## Organización del Sistema: Frontend y Backend
- Frontend (UI / Cliente): Encargado de la interfaz visual e interacción del usuario. Captura eventos, valida entradas iniciales y renderiza las vistas.
- Backend (API / Servidor): Contiene la lógica de negocio, reglas de validación, control de sesiones y procesamiento de datos.
- Comunicación: La interacción entre el Frontend y el Backend se realiza mediante peticiones HTTP/HTTPS asíncronas utilizando API REST con intercambio de datos en formato JSON y cabeceras de autorización JWT.

## Estado Actual del Proyecto
Versión v1.0.0 (Release Inicial). Arquitectura definida, modelo entidad-relación configurado, backend en desarrollo e integración visual maquetada.
