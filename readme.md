# 🛡️ Beelup OpsGuard | Operational Health Command Center

![Version](https://img.shields.io/badge/version-v55.0.0-blue) ![Stack](https://img.shields.io/badge/stack-Google%20Apps%20Script%20%7C%20Looker%20Studio-orange) ![Status](https://img.shields.io/badge/status-Production-green)

**OpsGuard** es una plataforma de observabilidad y orquestación operativa diseñada para monitorear, diagnosticar y gestionar la salud de infraestructura IoT distribuida (+3,000 dispositivos) mediante **observabilidad operativa continua basada en snapshots horarios**.

---

## 🚩 1. El Problema (Contexto de Negocio)

Beelup opera una red crítica de cámaras y servidores en múltiples sedes deportivas ("Clubes"). La gestión operativa enfrentaba desafíos de escalabilidad:

* **Fragmentación de Datos:** La información de estado residía en silos desconectados (APIs crudas, hojas de cálculo manuales, reportes de terceros).
* **Ruido vs. Señal:** Dificultad para distinguir fallas técnicas reales de problemas externos (cortes de internet del partner, obras en el club).
* **Reactividad:** La detección de incidentes dependía de reportes manuales, aumentando el MTTR (Mean Time To Resolution).
* **Falta de Visibilidad Ejecutiva:** No existía una "fuente de verdad" única para medir la salud de la red y el desempeño de los proveedores.

---

## 🎯 2. La Solución

Se diseñó e implementó un **ecosistema ETL Serverless** que ingesta telemetría, aplica reglas de negocio complejas y alimenta un centro de comando visual.

### Capacidades Core:
1.  **Ingesta Automatizada:** Pipeline ETL que normaliza datos de múltiples endpoints.
2.  **Motor de Reglas de Negocio:** Algoritmos que determinan la severidad y el impacto real (ej: diferenciar un "micro-corte" de una "falla crítica").
3.  **Persistencia Histórica:** Data Warehouse incremental para análisis de tendencias y SLAs.
4.  **Herramientas Operativas:** Módulos de soporte a la decisión (ej: *Smart VPN Finder* para balanceo de carga).

---

## 🏗️ 3. Arquitectura Técnica

El sistema sigue un patrón de **Arquitectura en Capas**, desacoplando la extracción de datos de la lógica de negocio.

```mermaid
graph TD
    A[📡 External APIs] -->|JSON Telemetry| B(📥 Extraction Layer)
    B -->|Raw Data| C{⚙️ Transformation Engine}
    
    subgraph "Domain Logic Core"
    C --> D[Business Rules]
    C --> E[Incident Detector]
    C --> F[Impact Analyzer]
    end
    
    D & E & F -->|Clean Data| G[(💾 Data Warehouse - Google Sheets)]
    
    G -->|"Operational Snapshots (Hourly)"| H[📊 Looker Studio Dashboard]
    G -->|Decision Support Tools| I[🛠️ Ops Tools / VPN Finder]
