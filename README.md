# Sistema de Monitoreo de Instrumentos Industriales de Campo

Sistema web para monitoreo en tiempo real de variables de campo (Presión, Temperatura, Caudal, Nivel, etc.) con histogramas, etiquetas ISA 5.1 y conversión de unidades.

## 🎯 Características Actuales (MVP)

- ✅ Dashboard con listado de instrumentos moqueados
- ✅ Visualización de variables de campo (Presión, Temperatura, Caudal, Nivel)
- ✅ Tags ISA 5.1 para identificación
- ✅ Conversión de unidades en tiempo real
- ✅ Histogramas por instrumento
- ✅ Datos moqueados con estructura preparada para DB

## 🚀 Características Futuras

- 🔄 Conexión a Base de Datos (MySQL → Optimizada según carga)
- 🔧 Backend API (Node.js/Python)
- 📡 Polling remoto de sensores en campo
- 🔌 Soporte Modbus RTU
- 📊 Alertas y notificaciones
- 👥 Sistema de usuarios y permisos

## 📁 Estructura del Proyecto

```
industrial-monitoring/
├── frontend/                 # Aplicación React + TypeScript
│   ├── src/
│   │   ├── components/      # Componentes reutilizables
│   │   ├── pages/           # Páginas principales
│   │   ├── services/        # Servicios API y lógica
│   │   ├── types/           # Tipos TypeScript
│   │   ├── hooks/           # Custom React hooks
│   │   ├── utils/           # Utilidades (conversiones, etc)
│   │   └── App.tsx          # Componente raíz
│   └── package.json
├── backend/                 # Backend (Node.js/Python - Por definir)
│   ├── src/
│   │   ├── routes/          # Rutas API
│   │   ├── controllers/      # Controladores
│   │   ├── services/        # Servicios de negocio
│   │   ├── models/          # Modelos de datos
│   │   └── config/          # Configuración
│   └── package.json
├── database/                # Scripts y migraciones
│   └── schema.sql           # Schema MySQL
└── docs/                    # Documentación
    └── ISA-5.1-tags.md      # Especificación ISA 5.1
```

## 🛠️ Tecnologías

### Frontend
- React 18+
- TypeScript
- Tailwind CSS
- Recharts (Gráficos/Histogramas)
- Axios (Cliente HTTP)

### Backend (Pendiente)
- Node.js/Express O Python/FastAPI
- MySQL (inicial)
- Modbus RTU (futuro)

## 📦 Instalación y Setup

### Frontend
```bash
cd frontend
npm install
npm start
```

### Backend (Próximamente)
```bash
cd backend
npm install
npm run dev
```

## 📝 Notas de Desarrollo

- Los datos están moqueados en `src/services/mockData.ts`
- La conexión API está preparada en `src/services/api.ts`
- Las conversiones de unidades están centralizadas en `src/utils/unitConversion.ts`
- Los tipos de datos están en `src/types/instruments.ts`

## 📡 Próximos Pasos

1. [ ] Validar diseño frontend
2. [ ] Decidir backend (Node.js vs Python)
3. [ ] Crear schemas MySQL
4. [ ] Implementar autenticación
5. [ ] Integración con BD
6. [ ] Polling de sensores remotos
7. [ ] Implementar Modbus RTU
