# Landing_HerramientaSeguridadBancaria

BankGuard - Detección de datos sensibles en código para instituciones financieras

## Tabla de contenidos
- [Descripción](#descripción)
- [Características](#características)
- [Arquitectura](#arquitectura)
- [Comenzando](#comenzando)
- [Uso](#uso)
- [Roadmap](#roadmap)
- [Contribuir](#contribuir)
- [Licencia](#licencia)
- [Contacto](#contacto)

## Descripción
BankGuard es una plataforma diseñada para detectar automáticamente credenciales, números de tarjeta, datos personales y cualquier información sensible que quede expuesta en el código de aplicaciones bancarias y fintech, antes de que un atacante lo haga.

## Características
- Detección inteligente de datos sensibles (PAN, CVV, cédulas, API keys, etc.)
- Motor MCP integrado con IDE para análisis en tiempo real
- Dashboard operativo con KPIs y alertas en tiempo real
- API RESTful para integración con sistemas existentes
- Arquitectura modular y desplegable con Docker
- Cumplimiento con PCI-DSS, SFC, Habeas Data, ISO 27001
- Audit logs append-only e inmutables
- Solo almacena snippets enmascarados, nunca datos reales

## Arquitectura
La plataforma consta de cuatro componentes principales:

```mermaid
graph TD
    A[Motor MCP] --> B[Backend API]
    B --> C[Dashboard]
    B --> D[Infraestructura]
    style A fill:#00ffd2,stroke:#00a37a,color:#070c10
    style B fill:#ff3d6e,stroke:#ff6b8e,color:#ffffff
    style C fill:#a78bfa,stroke:#8a73d9,color:#ffffff
    style D fill:#ffc947,stroke:#e6b43f,color:#070c10
```

### Componentes
1. **Motor MCP** (`mcp-server/`)
   - Detección inteligente de datos sensibles
   - Análisis estático integrado nativamente con IDEs

2. **Backend API** (`api/`)
   - FastAPI + SQLAlchemy async
   - Orquestación de hallazgos y gestión de audit logs

3. **Dashboard** (`dashboard/`)
   - React + Vite + TypeScript + Tailwind
   - KPIs en tiempo real y visualización de riesgos

4. **Infraestructura** (`infra/`)
   - Docker Compose + Keycloak
   - Despliegue reproducible y seguro

## Comenzando
### Prerrequisitos
- Docker y Docker Compose
- Node.js >= 16 (para desarrollo del dashboard)
- Python >= 3.9 (para desarrollo del backend)

### Instalación
1. Clone el repositorio
```bash
git clone https://github.com/BurbanoValentina/Landing_HerramientaSeguridadBancaria.git
cd Landing_HerramientaSeguridadBancaria
```

2. Inicie los servicios con Docker Compose
```bash
docker-compose up -d
```

3. Desarrolle los componentes individualmente (opcional)
```bash
# Backend
cd api
pip install -r requirements.txt
uvicorn main:app --reload

# Dashboard
cd dashboard
npm install
npm run dev
```

## Uso
Acceda al dashboard en `http://localhost:3000` para ver las detecciones y gestionar alertas.

## Roadmap
- [x] Landing page informativa
- [ ] Implementación del motor MCP básico
- [ ] API REST para reporte de hallazgos
- [ ] Dashboard de visualización
- [ ] Integración con IDEs (VS Code, JetBrains)
- [ ] Soporte para múltiples repositorios
- [ ] Alertas por email y Slack
- [ ] Informes de cumplimiento automatizados

## Contribuir
Las contribuciones son bienvenidas. Por favor, siga estos pasos:
1. Haga un fork del proyecto
2. Cree una rama para su feature (`git checkout -b feature/AmazingFeature`)
3. Haga commit de sus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Pushee a la rama (`git push origin feature/AmazingFeature`)
5. Abra un Pull Request

## Licencia
Distribuido bajo la Licencia MIT. Vea `LICENSE` para más información.

## Contacto
Valentina Burbano - valentina.burbano@example.com

Link del proyecto: https://github.com/BurbanoValentina/Landing_HerramientaSeguridadBancaria