# Vista de despliegue (modelo de despliegue)

Contenido tomado del **modelo de despliegue** definido en [Semana 2](Semana-2) (sección 4.6.4). Muestra la distribución en capas (cliente, handler, aplicación, servicios externos, persistencia) y dos regiones con alta disponibilidad.

---

## Modelo de despliegue

- **Capa de cliente:** Navegador Web, App Móvil (iOS/Android), Portal Hotelero.
- **Load Balancer global** hacia dos regiones.
- **Por región:** Handler (Rate Limiting + Auth), microservicios (Búsqueda, Reservas, Pagos, Otros: Hoteles, Usuarios, Notificaciones), servicios externos (Pasarela de Pagos, Push, Email, Info Hoteles, QR Check-in), persistencia (BD Primary/Standby, Caché, Motor de Búsqueda), almacenamiento/backups.
- **Replicación** intra-región (AZ-1A / AZ-1B) y cross-region entre Región 1 y Región 2.

```mermaid
graph TB
    subgraph CLIENTE["CAPA DE CLIENTE"]
        WEB["Navegador Web"]
        MOBILE["App Móvil<br/>iOS/Android"]
        PORTAL["Portal Hotelero"]
    end

    LB["Load Balancer Global"]
    
    WEB --> LB
    MOBILE --> LB
    PORTAL --> LB

    subgraph REGION1["═══════════════ REGIÓN 1 ═══════════════"]
        subgraph HANDLER1["HANDLER"]
            subgraph AZ1A["AZ-1A"]
                H1A["Handler<br/>2 instancias<br/>Rate Limiting + Auth"]
            end
            
            subgraph AZ1B["AZ-1B"]
                H1B["Handler<br/>2 instancias<br/>Rate Limiting + Auth"]
            end
        end

        subgraph APP1["CAPA DE APLICACIÓN"]
            subgraph BUSQUEDA1["Microservicio Búsqueda"]
                subgraph BUSQ_AZ1A["AZ-1A"]
                    BUSQ1A["Instancias<br/>Auto-scaling"]
                end
                subgraph BUSQ_AZ1B["AZ-1B"]
                    BUSQ1B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph RESERVAS1["Microservicio Reservas"]
                subgraph RES_AZ1A["AZ-1A"]
                    RES1A["Instancias<br/>Auto-scaling"]
                end
                subgraph RES_AZ1B["AZ-1B"]
                    RES1B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph PAGOS1["Microservicio Pagos"]
                subgraph PAG_AZ1A["AZ-1A"]
                    PAG1A["Instancias<br/>Auto-scaling"]
                end
                subgraph PAG_AZ1B["AZ-1B"]
                    PAG1B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph OTROS1["Otros Módulos"]
                OTR1["• Hoteles<br/>• Usuarios<br/>• Notificaciones"]
            end
        end

        H1A --> BUSQ1A
        H1A --> RES1A
        H1A --> PAG1A
        H1A --> OTR1
        H1B --> BUSQ1B
        H1B --> RES1B
        H1B --> PAG1B
        H1B --> OTR1

        subgraph EXTERNOS1["SERVICIOS EXTERNOS"]
            EXT1["Pasarela de Pagos<br/>Servicio Push<br/>Servicio Email<br/>Servicio Info Hoteles<br/>Servicio QR Check-in"]
        end

        PAG1A --> EXT1
        PAG1B --> EXT1
        OTR1 --> EXT1

        subgraph PERSISTENCIA1["CAPA DE PERSISTENCIA"]
            subgraph DB_AZ1A["AZ-1A"]
                DB1A["Base de Datos<br/>Primary"]
                CACHE1A["Caché Distribuido"]
                SEARCH1A["Motor de Búsqueda"]
            end
            
            subgraph DB_AZ1B["AZ-1B"]
                DB1B["Base de Datos<br/>Standby"]
                CACHE1B["Caché Distribuido"]
                SEARCH1B["Motor de Búsqueda"]
            end
            
            DB1A -.Replicación.- DB1B
            CACHE1A -.Replicación.- CACHE1B
            SEARCH1A -.Replicación.- SEARCH1B
        end

        BUSQ1A --> SEARCH1A
        BUSQ1B --> SEARCH1B
        BUSQ1A --> CACHE1A
        BUSQ1B --> CACHE1B
        RES1A --> DB1A
        RES1B --> DB1A
        PAG1A --> DB1A
        PAG1B --> DB1A
        OTR1 --> DB1A
        
        STORAGE1["ALMACENAMIENTO<br/>Backups"]
        
        DB1A --> STORAGE1
    end

    subgraph REGION2["═══════════════ REGIÓN 2 ═══════════════"]
        subgraph HANDLER2["HANDLER"]
            subgraph AZ2A["AZ-2A"]
                H2A["Handler<br/>2 instancias<br/>Rate Limiting + Auth"]
            end
            
            subgraph AZ2B["AZ-2B"]
                H2B["Handler<br/>2 instancias<br/>Rate Limiting + Auth"]
            end
        end

        subgraph APP2["CAPA DE APLICACIÓN"]
            subgraph BUSQUEDA2["Microservicio Búsqueda"]
                subgraph BUSQ_AZ2A["AZ-2A"]
                    BUSQ2A["Instancias<br/>Auto-scaling"]
                end
                subgraph BUSQ_AZ2B["AZ-2B"]
                    BUSQ2B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph RESERVAS2["Microservicio Reservas"]
                subgraph RES_AZ2A["AZ-2A"]
                    RES2A["Instancias<br/>Auto-scaling"]
                end
                subgraph RES_AZ2B["AZ-2B"]
                    RES2B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph PAGOS2["Microservicio Pagos"]
                subgraph PAG_AZ2A["AZ-2A"]
                    PAG2A["Instancias<br/>Auto-scaling"]
                end
                subgraph PAG_AZ2B["AZ-2B"]
                    PAG2B["Instancias<br/>Auto-scaling"]
                end
            end

            subgraph OTROS2["Otros Módulos"]
                OTR2["• Hoteles<br/>• Usuarios<br/>• Notificaciones"]
            end
        end

        H2A --> BUSQ2A
        H2A --> RES2A
        H2A --> PAG2A
        H2A --> OTR2
        H2B --> BUSQ2B
        H2B --> RES2B
        H2B --> PAG2B
        H2B --> OTR2

        subgraph EXTERNOS2["SERVICIOS EXTERNOS"]
            EXT2["Pasarela de Pagos<br/>Servicio Push<br/>Servicio Email<br/>Servicio Info Hoteles<br/>Servicio QR Check-in"]
        end

        PAG2A --> EXT2
        PAG2B --> EXT2
        OTR2 --> EXT2

        subgraph PERSISTENCIA2["CAPA DE PERSISTENCIA"]
            subgraph DB_AZ2A["AZ-2A"]
                DB2A["Base de Datos<br/>Primary"]
                CACHE2A["Caché Distribuido"]
                SEARCH2A["Motor de Búsqueda"]
            end
            
            subgraph DB_AZ2B["AZ-2B"]
                DB2B["Base de Datos<br/>Standby"]
                CACHE2B["Caché Distribuido"]
                SEARCH2B["Motor de Búsqueda"]
            end
            
            DB2A -.Replicación.- DB2B
            CACHE2A -.Replicación.- CACHE2B
            SEARCH2A -.Replicación.- SEARCH2B
        end

        BUSQ2A --> SEARCH2A
        BUSQ2B --> SEARCH2B
        BUSQ2A --> CACHE2A
        BUSQ2B --> CACHE2B
        RES2A --> DB2A
        RES2B --> DB2A
        PAG2A --> DB2A
        PAG2B --> DB2A
        OTR2 --> DB2A
        
        STORAGE2["ALMACENAMIENTO<br/>Backups"]
        
        DB2A --> STORAGE2
    end

    LB --> H1A
    LB --> H1B
    LB --> H2A
    LB --> H2B

    STORAGE1 ===|Replicación Cross-Region| STORAGE2
    DB1A -.Replicación Cross-Region.- DB2A

    classDef clienteClass fill:#ffffcc,stroke:#333,stroke-width:2px
    classDef handlerClass fill:#ccffcc,stroke:#333,stroke-width:2px
    classDef appClass fill:#cce5ff,stroke:#333,stroke-width:2px
    classDef externosClass fill:#e6e6e6,stroke:#333,stroke-width:2px
    classDef persistenciaClass fill:#ffcccc,stroke:#333,stroke-width:2px
    classDef storageClass fill:#ffe6cc,stroke:#333,stroke-width:2px
    
    class CLIENTE clienteClass
    class HANDLER1,HANDLER2 handlerClass
    class APP1,APP2,BUSQUEDA1,RESERVAS1,PAGOS1,OTROS1,BUSQUEDA2,RESERVAS2,PAGOS2,OTROS2 appClass
    class EXTERNOS1,EXTERNOS2 externosClass
    class PERSISTENCIA1,PERSISTENCIA2 persistenciaClass
    class STORAGE1,STORAGE2 storageClass
```

### Diagrama De despliegue Con Technologias 

```mermaid
graph TB
    subgraph CLIENTE["CAPA DE CLIENTE"]
        WEB["Navegador Web"]
        MOBILE["App Móvil<br/>iOS/Android"]
        PORTAL["Portal Hotelero"]
    end

    LB["Cloud Load Balancer<br/>(Global)"]
    
    WEB --> LB
    MOBILE --> LB
    PORTAL --> LB

    subgraph REGION1["═══════════════ REGIÓN 1 ═══════════════"]
        subgraph HANDLER1["HANDLER"]
            subgraph AZ1A["AZ-1A"]
                H1A["API Gateway + Handlers<br/>AWS API Gateway → k8s ingress<br/>Rate Limiting + Auth"]
            end
            
            subgraph AZ1B["AZ-1B"]
                H1B["API Gateway + Handlers<br/>AWS API Gateway → k8s ingress<br/>Rate Limiting + Auth"]
            end
        end

        subgraph APP1["CAPA DE APLICACIÓN (Kubernetes)"]
            subgraph BUSQUEDA1["Microservicio Búsqueda"]
                subgraph BUSQ_AZ1A["AZ-1A"]
                    BUSQ1A["Instancias (k8s pods)<br/>Auto-scaling"]
                end
                subgraph BUSQ_AZ1B["AZ-1B"]
                    BUSQ1B["Instancias (k8s pods)<br/>Auto-scaling"]
                end
            end

            subgraph RESERVAS1["Microservicio Reservas"]
                subgraph RES_AZ1A["AZ-1A"]
                    RES1A["Instancias (k8s pods)<br/>Auto-scaling"]
                end
                subgraph RES_AZ1B["AZ-1B"]
                    RES1B["Instancias (k8s pods)<br/>Auto-scaling"]
                end
            end

            subgraph PAGOS1["Microservicio Pagos"]
                subgraph PAG_AZ1A["AZ-1A"]
                    PAG1A["Instancias (k8s pods)<br/>Auto-scaling"]
                end
                subgraph PAG_AZ1B["AZ-1B"]
                    PAG1B["Instancias (k8s pods)<br/>Auto-scaling"]
                end
            end

            subgraph OTROS1["Otros Módulos"]
                OTR1["• Hoteles<br/>• Usuarios<br/>• Notificaciones"]
            end
        end

        H1A --> BUSQ1A
        H1A --> RES1A
        H1A --> PAG1A
        H1A --> OTR1
        H1B --> BUSQ1B
        H1B --> RES1B
        H1B --> PAG1B
        H1B --> OTR1

        subgraph EXTERNOS1["SERVICIOS EXTERNOS"]
            EXT1["Pasarela de Pagos<br/>Servicio Push<br/>Servicio Email<br/>Servicio Info Hoteles<br/>Servicio QR Check-in"]
        end

        PAG1A --> EXT1
        PAG1B --> EXT1
        OTR1 --> EXT1

        subgraph PERSISTENCIA1["CAPA DE PERSISTENCIA"]
            subgraph DB_AZ1A["AZ-1A"]
                DB1A["PostgreSQL (AWS RDS) — Primary"]
                CACHE1A["Redis (Elasticache)"]
                SEARCH1A["PostgreSQL (FT indexes / read replicas)"]
            end
            
            subgraph DB_AZ1B["AZ-1B"]
                DB1B["PostgreSQL (Standby / Replica)"]
                CACHE1B["Redis Replica"]
                SEARCH1B["PostgreSQL Replica"]
            end
            
            DB1A -.Replicación.- DB1B
            CACHE1A -.Replicación.- CACHE1B
            SEARCH1A -.Replicación.- SEARCH1B
        end

        BUSQ1A --> SEARCH1A
        BUSQ1B --> SEARCH1B
        BUSQ1A --> CACHE1A
        BUSQ1B --> CACHE1B
        RES1A --> DB1A
        RES1B --> DB1A
        PAG1A --> DB1A
        PAG1B --> DB1A
        OTR1 --> DB1A
        
        STORAGE1["Backups / S3 Glacier<br/>(S3 compatible)"]
        
        DB1A --> STORAGE1
    end

    subgraph REGION2["═══════════════ REGIÓN 2 ═══════════════"]
        subgraph HANDLER2["HANDLER"]
            subgraph AZ2A["AZ-2A"]
                H2A["API Gateway + Handlers<br/>AWS API Gateway → k8s ingress<br/>Rate Limiting + Auth"]
            end
            
            subgraph AZ2B["AZ-2B"]
                H2B["API Gateway + Handlers<br/>AWS API Gateway → k8s ingress<br/>Rate Limiting + Auth"]
            end
        end

        subgraph APP2["CAPA DE APLICACIÓN (Kubernetes)"]
            subgraph BUSQUEDA2["Microservicio Búsqueda"]
                subgraph BUSQ_AZ2A["AZ-2A"]
                    BUSQ2A["Instancias (k8s pods)<br/>Auto-scaling"]
                end
                subgraph BUSQ_AZ2B["AZ-2B"]
                    BUSQ2B["Instancias (k8s pods)<br/>Auto-scaling"]
                end
            end

            subgraph RESERVAS2["Microservicio Reservas"]
                subgraph RES_AZ2A["AZ-2A"]
                    RES2A["Instancias (k8s pods)<br/>Auto-scaling"]
                end
                subgraph RES_AZ2B["AZ-2B"]
                    RES2B["Instancias (k8s pods)<br/>Auto-scaling"]
                end
            end

            subgraph PAGOS2["Microservicio Pagos"]
                subgraph PAG_AZ2A["AZ-2A"]
                    PAG2A["Instancias (k8s pods)<br/>Auto-scaling"]
                end
                subgraph PAG_AZ2B["AZ-2B"]
                    PAG2B["Instancias (k8s pods)<br/>Auto-scaling"]
                end
            end

            subgraph OTROS2["Otros Módulos"]
                OTR2["• Hoteles<br/>• Usuarios<br/>• Notificaciones"]
            end
        end

        H2A --> BUSQ2A
        H2A --> RES2A
        H2A --> PAG2A
        H2A --> OTR2
        H2B --> BUSQ2B
        H2B --> RES2B
        H2B --> PAG2B
        H2B --> OTR2

        subgraph EXTERNOS2["SERVICIOS EXTERNOS"]
            EXT2["Pasarela de Pagos<br/>Servicio Push<br/>Servicio Email<br/>Servicio Info Hoteles<br/>Servicio QR Check-in"]
        end

        PAG2A --> EXT2
        PAG2B --> EXT2
        OTR2 --> EXT2

        subgraph PERSISTENCIA2["CAPA DE PERSISTENCIA"]
            subgraph DB_AZ2A["AZ-2A"]
                DB2A["PostgreSQL (AWS RDS) — Primary"]
                CACHE2A["Redis (Elasticache)"]
                SEARCH2A["PostgreSQL (FT indexes / read replicas)"]
            end
            
            subgraph DB_AZ2B["AZ-2B"]
                DB2B["PostgreSQL (Standby / Replica)"]
                CACHE2B["Redis Replica"]
                SEARCH2B["PostgreSQL Replica"]
            end
            
            DB2A -.Replicación.- DB2B
            CACHE2A -.Replicación.- CACHE2B
            SEARCH2A -.Replicación.- SEARCH2B
        end

        BUSQ2A --> SEARCH2A
        BUSQ2B --> SEARCH2B
        BUSQ2A --> CACHE2A
        BUSQ2B --> CACHE2B
        RES2A --> DB2A
        RES2B --> DB2A
        PAG2A --> DB2A
        PAG2B --> DB2A
        OTR2 --> DB2A
        
        STORAGE2["Backups / S3 Glacier<br/>(S3 compatible)"]
        
        DB2A --> STORAGE2
    end

    LB --> H1A
    LB --> H1B
    LB --> H2A
    LB --> H2B

    STORAGE1 ===|Replicación Cross-Region| STORAGE2
    DB1A -.Replicación Cross-Region.- DB2A

    subgraph INFRA["Infra compartida / Observabilidad / Events"]
      KAFKA["Apache Kafka (topics)"]
      OTEL["OpenTelemetry collectors / Jaeger"]
      PROM["Prometheus (metrics)"]
      S3["S3 (buckets)"]
    end

    KAFKA --> OTEL
    KAFKA --> PROM
    DB1A --> S3
    DB2A --> S3

    classDef clienteClass fill:#ffffcc,stroke:#333,stroke-width:2px
    classDef handlerClass fill:#ccffcc,stroke:#333,stroke-width:2px
    classDef appClass fill:#cce5ff,stroke:#333,stroke-width:2px
    classDef externosClass fill:#e6e6e6,stroke:#333,stroke-width:2px
    classDef persistenciaClass fill:#ffcccc,stroke:#333,stroke-width:2px
    classDef storageClass fill:#ffe6cc,stroke:#333,stroke-width:2px
    
    class CLIENTE clienteClass
    class HANDLER1,HANDLER2 handlerClass
    class APP1,APP2,BUSQUEDA1,RESERVAS1,PAGOS1,OTROS1,BUSQUEDA2,RESERVAS2,PAGOS2,OTROS2 appClass
    class EXTERNOS1,EXTERNOS2 externosClass
    class PERSISTENCIA1,PERSISTENCIA2 persistenciaClass
    class STORAGE1,STORAGE2 storageClass
```

---

[← Vista funcional](Vista-Funcional-TravelHub) | [Semana 4](Semana-4)
