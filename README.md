<div align="center">

<img src="./diagramas-y-capturas/logo-oficial-mia.png" alt="Mía Copa Vital" width="160" />

# Mía Copa Vital — Plataforma Serverless de Bienestar Íntimo y Comercio Especializado

[![Next.js](https://img.shields.io/badge/Next.js-App%20Router-221649?style=for-the-badge&logo=nextdotjs&logoColor=F8E3F9)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-371E63?style=for-the-badge&logo=typescript&logoColor=F8E3F9)](https://www.typescriptlang.org/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Pages%20%26%20Workers-7F3BA1?style=for-the-badge&logo=cloudflare&logoColor=F8E3F9)](https://workers.cloudflare.com/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20RLS-552A81?style=for-the-badge&logo=supabase&logoColor=F8E3F9)](https://supabase.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-Design%20Tokens-A265C4?style=for-the-badge&logo=tailwindcss&logoColor=F8E3F9)](https://tailwindcss.com/)

**Evaluación heurística de tallaje, CRM/Mini-ERP nativo en PostgreSQL y orquestación omnicanal serverless ($0/mes en infraestructura edge).**

</div>

---

## Descripción Técnica del Proyecto

**Mía Copa Vital** es una plataforma digital integral enfocada en salud menstrual sostenible y comercio especializado en Colombia. El sistema resuelve la fricción en la adopción de productos reutilizables mediante un motor determinista de tallaje (`HeuristicSizingEngine`), seguimiento privado de leads con atribución UTM y una arquitectura omnicanal desacoplada sobre **Cloudflare Workers** y **Supabase (PostgreSQL + Row-Level Security)**.

> [!NOTE]
> Este repositorio público funciona como **vitrina técnica y documental**. El código fuente privado, migraciones y credenciales operan en un repositorio privado aislado bajo políticas estrictas de seguridad.

---

## Arquitectura Serverless y Flujo de Datos

```mermaid
flowchart LR
    V["Usuaria<br/>(Web / IG / FB / WA)"] -->|"Parámetros UTM"| WEB["Landing + Test Interactivo<br/>(Next.js · Cloudflare Pages)"]
    WEB -->|"POST /api/v1/leads/quiz"| EDGE["Edge Gateway<br/>(Cloudflare Worker · TypeScript)"]
    EDGE -->|"RPC Atómico & RLS"| DB["Supabase PostgreSQL<br/>(mcv_inventory · mcv_orders · mcv_quiz_leads)"]
    EDGE -->|"Mensajería & Audio STT/TTS"| WA["Canal WhatsApp<br/>(Asistente Comercial)"]
    EDGE -->|"Graph API v21.0"| META["Instagram & Facebook<br/>(Portal Editorial + Analítica)"]

    classDef base fill:#221649,stroke:#D5A9E5,color:#F8E3F9
    classDef surface fill:#371E63,stroke:#A265C4,color:#F8E3F9
    classDef accent fill:#7F3BA1,stroke:#F8E3F9,color:#F8E3F9

    class V,DB base
    class WEB,EDGE surface
    class WA,META accent
```

---

## Pilares de Ingeniería Implementados

1. **Motor Heurístico de Tallaje y Bienestar (`HeuristicSizingEngine`):**
   - Evalúa variables fisiológicas (rango etario, partos vaginales, intensidad de flujo, sensibilidad/estrechez y preferencia sin succión) para recomendar con precisión talla (`XS`, `S`, `L`) o alternativas externas (*Toallas de Tela Pétalos Lunares*).
   - Captura atribución UTM (`utm_source`, `utm_medium`, `utm_campaign`) en Supabase y genera enlace directo prellenado hacia WhatsApp.
2. **CRM y Mini-ERP Nativo en PostgreSQL (`$0/mes`):**
   - Control transaccional de inventario con reserva atómica multi-ítem y compensación automática (`rollback`) para evitar sobreventa.
   - Gestión unificada de leads, clientas, órdenes, comprobantes OCR y políticas dinámicas de despacho desde Cali.
3. **Orquestación Multimodal y Editorial en Edge:**
   - Procesamiento de audio (STT/TTS), visión computacional para lectura de comprobantes y ubicación inteligente de marca de agua sin obstruir rostros o productos.
   - Portal editorial protegido con tokens HMAC-SHA256 para planificación AIDA y publicación directa en Meta Graph API v21.0.
4. **Sistema de Diseño Anti-Tarot & Accesibilidad WCAG 2.1 AA:**
   - Paleta proporcional: **48%** base cósmica suave (`#221649`, `#371E63`, `#150E32`), **28%** acentos femeninos (`#A265C4`, `#7F3BA1`, `#AE41C4`, `#552A81`), **22%** luz y lectura (`#F8E3F9`, `#D5A9E5`).

---

## Ecosistema de Productos

<div align="center">

| Kit Esencial Órbita | Kit MCV Constelación | Disco Menstrual Nébula | Pétalos Lunares (Tela) |
| :---: | :---: | :---: | :---: |
| <img src="./diagramas-y-capturas/01-kit-esencial-orbita.jpg" width="180" alt="Kit Esencial Órbita" /> | <img src="./diagramas-y-capturas/02-kit-mcv-constelacion.jpg" width="180" alt="Kit MCV Constelación" /> | <img src="./diagramas-y-capturas/06-disco-nebula-purpura.jpg" width="180" alt="Disco Nébula" /> | <img src="./diagramas-y-capturas/09-petalos-lunares-toallas-tela.jpg" width="180" alt="Pétalos Lunares" /> |

</div>

---

## Stack Tecnológico

| Capa | Tecnología | Propósito |
| :--- | :--- | :--- |
| **Frontend** | Next.js (App Router) + TypeScript + Tailwind CSS | Landing Page, Test Interactivo de Tallaje y base e-commerce |
| **Edge Backend** | Cloudflare Workers + Pages | Gateway serverless, validación HMAC, webhooks y crons |
| **Base de Datos** | Supabase (PostgreSQL + RLS + Storage) | Inventario transaccional, CRM/Mini-ERP, leads y activos |
| **IA Multimodal** | Gemini API + Cloudflare Workers AI | Razonamiento contextual, visión, STT/TTS y analítica |
| **Pruebas** | Node.js Test Runner (`node --test`) | Suite automatizada de regresión sobre flujos y seguridad |

---

<div align="center">
  <sub>Arquitectura e ingeniería de software desarrollada por <strong>DP Studio</strong></sub>
</div>
