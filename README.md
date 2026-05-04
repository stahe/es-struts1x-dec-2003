# Introducción al marco Struts 1.x

👉 **Curso en línea:**
[Introducción al marco Struts 1.x a través de ejemplos (diciembre de 2003)](https://stahe.github.io/es-struts1x-dec-2003/)

---

## Objetivos

El objetivo de este proyecto es explorar el marco de desarrollo **Struts 1.x**, que tiene su origen en el proyecto Jakarta Struts de la **Apache Software Foundation**.

Struts proporciona un marco estándar para desarrollar aplicaciones web Java basadas en el patrón arquitectónico **MVC (Modelo-Vista-Controlador)**.

Los objetivos educativos son:

* Comprender los principios del modelo MVC
* Estructurar correctamente una aplicación web Java
* Separar claramente la presentación, la lógica de la aplicación y el acceso a los datos
* Implementar esta arquitectura utilizando Servlets y JSP

---

## El modelo MVC

El modelo **MVC (Modelo-Vista-Controlador)** tiene como objetivo separar:
| Capa             | Función                  |
| ------------------ | --------------------- |
| **Vista (V)**        | Interfaz de usuario |
| **Controlador (C)** | Lógica de la aplicación |
| **Modelo (M)**     | Acceso a datos     |

Esta arquitectura también se conoce como **arquitectura de tres capas**.

### 1️⃣ Vista – Interfaz de usuario

* Normalmente, un navegador web
* También puede ser una aplicación independiente
* Envía solicitudes HTTP y formatea los resultados

### 2️⃣ Controlador – Lógica de la aplicación

* Procesa las solicitudes de los usuarios
* Coordina las tareas de procesamiento
* Recurre a clases de negocio y fuentes de datos

### 3️⃣ Modelo – Fuentes de datos

Puede consistir en:
*
* Bases de datos
* Archivos planos
* Servicios web
* Directorio LDAP
* Cualquier otra fuente persistente
*
* El objetivo principal del modelo MVC es mantener una **fuerte independencia** entre estas tres capas con el fin de limitar el impacto de los cambios.
*
*
---

## MVC con Servlets y JSP

Al aplicar MVC con tecnologías Java EE tradicionales (Servlets + JSP), la arquitectura se organiza de la siguiente manera:

### 🔹 Controlador
* Un **Servlet** actúa como punto de entrada de la aplicación
* Centraliza las solicitudes HTTP

### 🔹 Lógica de negocio
* Conjunto de **clases de negocio**
* Implementa las reglas funcionales

### 🔹 Acceso a datos

* **Clases de acceso a datos (DAO)**
* Interactúan con bases de datos u otros sistemas

### 🔹 Vistas

* Páginas **JSP**
* Responsables de la presentación

---

## ¿Por qué Struts?

Struts formaliza esta organización mediante:

* La centralización del control de solicitudes
* Estandarizando la gestión de acciones
* Facilitando la separación de responsabilidades
* Estructurando las aplicaciones web Java de forma industrial

De este modo, proporciona un marco robusto para desarrollar aplicaciones web que se adhieran estrictamente a la arquitectura MVC.

---

## Destinatarios

* Estudiantes de informática
* Desarrolladores web Java
* Personas que deseen comprender la arquitectura MVC aplicada a las aplicaciones web

---

## Tecnologías tratadas:

* Java
* Servlets
* JSP
* Arquitectura MVC
* Marco Struts 1.x

---

## Licencia

Material educativo destinado a uso académico.

Serge Tahé, diciembre de 2003