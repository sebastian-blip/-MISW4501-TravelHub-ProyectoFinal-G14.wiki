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

### Diagrama De despliegue Con Tecnologias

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

### Modelo de despliegue Final
```mermaid
graph TB
  %% Multi-region deployment diagram (VPCs, AZs, Kubernetes nodes and protocols)
  Internet((Internet))

  subgraph EDGE_VPC["VPC - Edge (Public)"]
    LB["Cloud Load Balancer\n(Global)"]
    APIGW["API Gateway\n(Routing, Rate Limiting)"]
    AUTH["Authentication\nJWT/OAuth, MFA, RBAC"]
    SD["Service Discovery\nConsul / Eureka"]
    LOAD["Load Balancer\nNginx/HAProxy (SSL/TLS)"]
    MobileApp["Mobile App (iOS/Android)"]
    WebApp["Web Application (React/Next.js)"]
  end

  MobileApp -->|"HTTPS 443"| APIGW
  WebApp -->|"HTTPS 443"| APIGW
  Internet -.-|"HTTPS 443"| LB
  LB -.-|"HTTPS 443"| LOAD
  LOAD -.-|"HTTPS 443"| APIGW
  APIGW -->|"auth/authz"| AUTH
  APIGW -.->|"service discovery"| SD

  %% REGION 1
  subgraph REGION1["REGION 1 - us-east-1"]
    subgraph VPC_APP_R1["VPC - Application (Private) - R1"]
      subgraph EKS_R1["EKS Cluster (K8s) - R1"]
        direction TB
        subgraph NAMESPACE_INGRESS_R1["Namespace: ingress"]
          INGRESS_R1["Ingress Controller (NGINX/ALB)\n(NodePort/Ingress)"]
        end

        subgraph NAMESPACE_CORE_R1["Namespace: core"]
          %% AZ replication: two AZs with pods (conceptual)
          subgraph AZ1A_R1["AZ-1A"]
            search_r1a["search-service (pods)\nport:8080"]
            inventory_r1a["inventory-service (pods)\nport:8080"]
            reservation_r1a["reservation-service (pods)\nport:8080"]
            payment_r1a["payment-service (pods)\nport:8080"]
            user_r1a["user-service (pods)\nport:8080"]
            hotel_r1a["hotel-service (pods)\nport:8080"]
            review_r1a["review-service (pods)\nport:8080"]
          end
          subgraph AZ1B_R1["AZ-1B"]
            search_r1b["search-service (pods)\nport:8080"]
            inventory_r1b["inventory-service (pods)\nport:8080"]
            reservation_r1b["reservation-service (pods)\nport:8080"]
            payment_r1b["payment-service (pods)\nport:8080"]
            user_r1b["user-service (pods)\nport:8080"]
            hotel_r1b["hotel-service (pods)\nport:8080"]
            review_r1b["review-service (pods)\nport:8080"]
          end
        end

        subgraph NAMESPACE_APOYO_R1["Namespace: apoyo"]
          notification_r1a["notification-service (pods)\nport:8080"]
          notification_r1b["notification-service (pods)\nport:8080"]
          analytics_r1a["analytics-service (pods)\nport:8080"]
          analytics_r1b["analytics-service (pods)\nport:8080"]
          currency_r1a["currency-service (pods)\nport:8080"]
          currency_r1b["currency-service (pods)\nport:8080"]
          tour_r1a["tour-service (pods)\nport:8080"]
          tour_r1b["tour-service (pods)\nport:8080"]
          storage_r1a["storage-service (pods)\nport:8080"]
          storage_r1b["storage-service (pods)\nport:8080"]
          checkin_r1a["checkin-service (pods)\nport:8080"]
          checkin_r1b["checkin-service (pods)\nport:8080"]
          audit_r1a["audit-service (pods)\nport:8080"]
          audit_r1b["audit-service (pods)\nport:8080"]
        end
      end
    end
  end

  %% REGION 2
  subgraph REGION2["REGION 2 - us-west-2"]
    subgraph VPC_APP_R2["VPC - Application (Private) - R2"]
      subgraph EKS_R2["EKS Cluster (K8s) - R2"]
        direction TB
        subgraph NAMESPACE_INGRESS_R2["Namespace: ingress"]
          INGRESS_R2["Ingress Controller (NGINX/ALB)"]
        end

        subgraph NAMESPACE_CORE_R2["Namespace: core"]
          subgraph AZ2A_R2["AZ-2A"]
            search_r2a["search-service (pods)\nport:8080"]
            inventory_r2a["inventory-service (pods)\nport:8080"]
            reservation_r2a["reservation-service (pods)\nport:8080"]
            payment_r2a["payment-service (pods)\nport:8080"]
            user_r2a["user-service (pods)\nport:8080"]
            hotel_r2a["hotel-service (pods)\nport:8080"]
            review_r2a["review-service (pods)\nport:8080"]
          end
          subgraph AZ2B_R2["AZ-2B"]
            search_r2b["search-service (pods)\nport:8080"]
            inventory_r2b["inventory-service (pods)\nport:8080"]
            reservation_r2b["reservation-service (pods)\nport:8080"]
            payment_r2b["payment-service (pods)\nport:8080"]
            user_r2b["user-service (pods)\nport:8080"]
            hotel_r2b["hotel-service (pods)\nport:8080"]
            review_r2b["review-service (pods)\nport:8080"]
          end
        end

        subgraph NAMESPACE_APOYO_R2["Namespace: apoyo"]
          notification_r2a["notification-service (pods)\nport:8080"]
          notification_r2b["notification-service (pods)\nport:8080"]
          analytics_r2a["analytics-service (pods)\nport:8080"]
          analytics_r2b["analytics-service (pods)\nport:8080"]
          currency_r2a["currency-service (pods)\nport:8080"]
          currency_r2b["currency-service (pods)\nport:8080"]
          tour_r2a["tour-service (pods)\nport:8080"]
          tour_r2b["tour-service (pods)\nport:8080"]
          storage_r2a["storage-service (pods)\nport:8080"]
          storage_r2b["storage-service (pods)\nport:8080"]
          checkin_r2a["checkin-service (pods)\nport:8080"]
          checkin_r2b["checkin-service (pods)\nport:8080"]
          audit_r2a["audit-service (pods)\nport:8080"]
          audit_r2b["audit-service (pods)\nport:8080"]
        end
      end
    end
  end

  %% Edge to region ingress
  APIGW -->|"HTTPS 443 (VPC Link / Regional)"| INGRESS_R1
  APIGW -->|"HTTPS 443 (VPC Link / Regional)"| INGRESS_R2

  INGRESS_R1 -->|"HTTP 80 / gRPC"| search_r1a
  INGRESS_R1 -->|"HTTP 80 / gRPC"| reservation_r1a
  INGRESS_R1 -->|"HTTP 80 / gRPC"| payment_r1a
  INGRESS_R1 -->|"HTTP 80 / gRPC"| notification_r1a

  INGRESS_R2 -->|"HTTP 80 / gRPC"| search_r2a
  INGRESS_R2 -->|"HTTP 80 / gRPC"| reservation_r2a
  INGRESS_R2 -->|"HTTP 80 / gRPC"| payment_r2a
  INGRESS_R2 -->|"HTTP 80 / gRPC"| notification_r2a

  %% Support services (distributed)
  notification_r1a -->|"Publishes/Consumes (Broker)"| BROKER_R1
  notification_r1b -->|"Publishes/Consumes (Broker)"| BROKER_R1
  notification_r2a -->|"Publishes/Consumes (Broker)"| BROKER_R2
  notification_r2b -->|"Publishes/Consumes (Broker)"| BROKER_R2
  analytics_r1a["analytics-service (pods)\nport:8080"]
  analytics_r1b["analytics-service (pods)\nport:8080"]
  currency_r1a["currency-service (pods)\nport:8080"]
  currency_r1b["currency-service (pods)\nport:8080"]
  tour_r1a["tour-service (pods)\nport:8080"]
  tour_r1b["tour-service (pods)\nport:8080"]
  storage_r1a["storage-service (pods)\nport:8080"]
  storage_r1b["storage-service (pods)\nport:8080"]
  checkin_r1a["checkin-service (pods)\nport:8080"]
  checkin_r1b["checkin-service (pods)\nport:8080"]

  %% Core publishes events consumed by support services
  reservation_r1a -->|"reservation.created (pub/sub)"| BROKER_R1
  reservation_r1b -->|"reservation.created (pub/sub)"| BROKER_R1
  payment_r1a -->|"payment.processed (pub/sub)"| BROKER_R1
  payment_r2a -->|"payment.processed (pub/sub)"| BROKER_R2
  inventory_r1a -->|"inventory.updated (pub/sub)"| BROKER_R1
  inventory_r1b -->|"inventory.updated (pub/sub)"| BROKER_R1

  %% Data / infra per region
  subgraph DATA_R1["Data / Infra - R1"]
    RDS_R1["PostgreSQL RDS (Primary)\n5432 TLS"]
    BROKER_R1["Message Broker (Redis) - R1\nPub/Sub / Streams\n6379"]
    REDIS_R1["Redis (Cache) - Primary\n6379"]
    S3_R1["S3 (bucket)\nHTTPS 443"]
    OTEL_R1["OTel Collector / Jaeger - R1\nOTLP 4317"]
    PROM_R1["Prometheus - R1\n(scrape)"]
  end

  subgraph DATA_R2["Data / Infra - R2"]
    RDS_R2["PostgreSQL RDS (Replica)\n5432 TLS"]
    BROKER_R2["Message Broker (Redis) - R2\nPub/Sub / Streams\n6379"]
    REDIS_R2["Redis (Cache) - Replica\n6379"]
    S3_R2["S3 (bucket Replica)\nHTTPS 443"]
    OTEL_R2["OTel Collector / Jaeger - R2\nOTLP 4317"]
    PROM_R2["Prometheus - R2\n(scrape)"]
  end

  %% Protocol-labelled links (regional)
  search_r1a -.->|"TCP 5432 (TLS)"| RDS_R1
  reservation_r1a -.->|"TCP 5432 (TLS)"| RDS_R1
  payment_r1a -.->|"TCP 5432 (TLS)"| RDS_R1
  search_r2a -.->|"TCP 5432 (TLS)"| RDS_R2

  search_r1a -.->|"TCP 6379"| REDIS_R1
  search_r2a -.->|"TCP 6379"| REDIS_R2

  reservation_r1a -.->|"TCP 6379"| BROKER_R1
  reservation_r2a -.->|"TCP 6379"| BROKER_R2

  notification_r1a -.->|"HTTPS 443 (S3 uploads)"| S3_R1
  notification_r2a -.->|"HTTPS 443 (S3 uploads)"| S3_R2

  BROKER_R1 -->|"metrics / traces"| OTEL_R1
  BROKER_R2 -->|"metrics / traces"| OTEL_R2

  %% External Integrations
  subgraph EXTERNAL["Servicios Externos (Integraciones)"]
    PAYMENTS["Payment Gateway (Stripe/PSP)"]
    EMAILSMS["Email/SMS Provider (SES/Twilio)"]
    PMS["PMS Integration / Hotel APIs"]
    CURRENCY_EX["Currency Exchange APIs"]
    MAPS["Maps / Geolocation APIs"]
    CDN["CDN / External Storage"]
  end

  payment_r1a -.->|"HTTPS"| PAYMENTS
  notification_r1a -.->|"HTTPS"| EMAILSMS
  tour_r1a -.->|"HTTPS"| PMS
  currency_r1a -.->|"HTTPS"| CURRENCY_EX
  storage_r1a -.->|"HTTPS (S3)"| CDN

  %% Cross-region replication
  RDS_R1 -.Replicación Cross-Region.- RDS_R2
  S3_R1 ===|Cross-Region Replication| S3_R2
  KAFKA_R1 -.Replicación.- KAFKA_R2

  classDef vpcClass fill:#f0f4ff,stroke:#333
  class EDGE_VPC,VPC_APP_R1,VPC_APP_R2,DATA_R1,DATA_R2 vpcClass

```


---

[← Vista funcional](Vista-Funcional-TravelHub) | [Semana 4](Semana-4)
