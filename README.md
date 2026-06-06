# Sistema Inteligente de Gestion de Parqueadero Siglo XXI

Frontend empresarial construido con React JS, Vite, JavaScript, Redux Toolkit, React Router DOM, Axios, CSS Modules, React Hook Form, SweetAlert2, Framer Motion y Recharts.

## 1. Instalacion y dependencias

```bash
npm install
npm run dev
npm run build
```

Dependencias clave:

- `@reduxjs/toolkit` y `react-redux`: estado global.
- `react-router-dom`: rutas publicas, privadas, lazy loading y guards.
- `axios`: cliente HTTP centralizado con interceptores.
- `*.module.css`: estilos encapsulados por componente con CSS Modules.
- `react-hook-form`: formularios performantes y validables.
- `sweetalert2`: alertas y confirmaciones.
- `framer-motion`: microinteracciones.
- `recharts`: graficas administrativas.
- `lucide-react`: iconografia consistente.

## 2. Configuracion inicial

`src/main.jsx` monta `Provider` de Redux y `BrowserRouter`. `src/App.jsx` delega toda la navegacion a `src/routes/AppRouter.jsx`.

`vite.config.js` usa solo el plugin de React. `src/index.css` importa `styles/globals.css`, que orquesta variables, reset, tipografia, animaciones y temas.

## 3. Estructura profesional

- `src/app`: configuracion global de aplicacion. Contiene `store.js`, que registra los slices.
- `src/assets`: imagenes, iconos y logos. Separa recursos visuales del codigo funcional.
- `src/components`: componentes reutilizables, sin dependencia de una pagina concreta. Facilita consistencia y escalabilidad.
- `src/components/ui`: primitivas desacopladas como Button, Input, Select, Modal, Table, Badge, Pagination, SearchBar, EmptyState y ConfirmDialog.
- `src/components/forms`: formularios reutilizables basados en React Hook Form.
- `src/components/tables`: carpeta preparada para tablas especializadas.
- `src/components/cards`: tarjetas de metricas y bloques repetibles.
- `src/components/charts`: graficas con Recharts.
- `src/components/modals`: carpeta preparada para modales de dominio.
- `src/components/alerts`: carpeta preparada para alertas especializadas.
- `src/components/layouts`: Sidebar, Navbar, Footer, DashboardHeader y configuracion de menus.
- `src/features`: estado y logica de dominio por modulo. Cada feature puede crecer con slice, thunks, selectors y componentes propios.
- `src/hooks`: hooks reutilizables como `useAuth` y `useFilteredData`.
- `src/layouts`: layouts independientes por rol: Admin, Colaborador y Cliente.
- `src/pages`: pantallas ruteables agrupadas por contexto.
- `src/routes`: router, rutas protegidas y rutas por rol.
- `src/services`: cliente Axios, endpoints y servicios preparados para backend.
- `src/utils`: constantes, helpers y mock data.
- `src/styles`: tokens o CSS compartido futuro.

Esta separacion evita mezclar UI, reglas de negocio, datos, rutas y servicios. Cada modulo puede crecer sin convertir el proyecto en una sola carpeta de componentes acoplados.

## 4. CSS Modules

Tailwind CSS fue eliminado por completo. El proyecto ahora usa CSS tradicional modular:

- `src/styles/globals.css`: punto de entrada global.
- `src/styles/variables.css`: colores, sombras, espaciado, radios, z-index y transiciones.
- `src/styles/reset.css`: normalizacion ligera.
- `src/styles/typography.css`: reglas base de texto.
- `src/styles/animations.css`: keyframes compartidos.
- `src/styles/themes.css`: variables preparadas para tema oscuro.

Cada componente visual real vive en una carpeta propia:

```text
Button/
├── Button.jsx
└── Button.module.css
```

Los archivos `.module.css` encapsulan las clases, reducen colisiones globales y permiten evolucionar cada componente sin afectar otros modulos. El responsive se maneja con media queries mobile first dentro del modulo correspondiente.

## 5. Redux Toolkit

`src/app/store.js` registra:

- `authSlice`: login, logout, persistencia local, token JWT simulado, refresh token preparado y expiracion de sesion.
- `clienteSlice`: CRUD local de clientes y busqueda preparada.
- `vehiculoSlice`: CRUD local de carros y motocicletas.
- `ticketSlice`: creacion de tickets y cierre de salida.
- `pagoSlice`: registro de pagos y transacciones simuladas.
- `parqueaderoSlice`: sedes, espacios, disponibilidad y ocupacion.
- `reporteSlice`: metricas, ingresos, ocupacion y facturas.

Redux Toolkit simplifica reducers con `createSlice`, permite mutacion aparente segura mediante Immer y centraliza el estado compartido entre dashboards, tablas y flujos operativos.

## 6. Sistema de rutas

Rutas publicas:

- `/login`
- `/recuperar-password`

Rutas privadas Admin:

- `/admin/dashboard`
- `/admin/clientes`
- `/admin/vehiculos`
- `/admin/parqueaderos`
- `/admin/reportes`
- `/admin/facturas`
- `/admin/pagos`

Rutas privadas Colaborador:

- `/colaborador/dashboard`
- `/colaborador/ingresos`
- `/colaborador/salidas`
- `/colaborador/tickets`

Rutas privadas Cliente:

- `/cliente/dashboard`
- `/cliente/historial`
- `/cliente/facturas`
- `/cliente/perfil`

`ProtectedRoute` valida autenticacion y expiracion. `RoleRoute` valida permisos y redirige al dashboard correcto si el usuario intenta entrar a una zona no autorizada. Las paginas cargan con `lazy` y `Suspense`.

## 7. Layouts

Cada rol usa un layout independiente:

- `AdminLayout`: acceso total, reportes, facturas, pagos, clientes, vehiculos y parqueaderos.
- `ColaboradorLayout`: operacion diaria, entradas, salidas y tickets.
- `ClienteLayout`: portal de historial, facturas, vehiculos y perfil.

`Sidebar` toma menus dinamicos segun rol, `Navbar` muestra usuario actual y logout, `Footer` centraliza informacion base y `DashboardHeader` estandariza encabezados.

## 8. Componentes reutilizables

Los componentes de `components/ui` reciben props claras, no conocen Redux ni servicios y se pueden reutilizar en cualquier modulo. `EntityForm` genera formularios declarativos con validaciones. `Table` renderiza columnas configurables y badges de estado.

## 9. Dashboards

Admin:

- metricas de ingresos, ocupacion, tickets y espacios.
- grafica de ingresos diarios.
- grafica de ocupacion por tipo.
- actividad reciente de tickets.

Colaborador:

- tickets activos.
- espacios disponibles.
- ingresos y salidas recientes.

Cliente:

- vehiculos registrados.
- facturas.
- historial de visitas.

## 10. Modulos CRUD

Implementados con mocks:

- Clientes: crear, listar, buscar y eliminar.
- Vehiculos: carros, motocicletas y asociacion con clientes.
- Parqueaderos: sedes, capacidad y ocupacion.
- Tickets: entrada automatica y cierre de salida.
- Facturas: consulta de estados, impuestos y totales.
- Pagos: metodos y transacciones.
- Reportes: ingresos, ocupacion y vehiculos activos.

## 11. Servicios API

`src/services/axiosClient.js` centraliza:

- `baseURL` por `VITE_API_URL`.
- token automatico desde `localStorage`.
- interceptor de errores.
- evento de sesion expirada para futura integracion global.
- refresh token preparado en `authService`.

`endpoints.js` define rutas REST. Cada servicio (`authService`, `clienteService`, `vehiculoService`, `ticketService`, `pagoService`, `facturaService`) encapsula llamadas HTTP para que las paginas no dependan directamente de Axios.

## 12. Hooks personalizados

- `useAuth`: expone usuario, rol e indicador de autenticacion.
- `useFilteredData`: prepara filtrado reutilizable para tablas y listados.

## 13. Optimizacion

- Lazy loading por pagina.
- Componentes desacoplados.
- Estado global por dominio.
- Mocks aislados en `utils/mockData.js`.
- Graficas y SweetAlert cargan en chunks separados durante build.
- Servicios listos para cambiar mocks por API real sin reescribir la UI.

## 14. Buenas practicas

- Arquitectura modular por responsabilidad.
- Rutas protegidas y validacion por rol.
- Formularios con validacion declarativa.
- Tablas y componentes reutilizables.
- Separacion entre presentacion, estado y servicios.
- Comentarios solo donde aclaran decisiones importantes.
- Diseño responsive con CSS Modules, profesional y preparado para dark mode.

## Usuarios demo

- Admin: `admin@sigloxxi.com` / `123456`
- Colaborador: `colaborador@sigloxxi.com` / `123456`
- Cliente: `cliente@sigloxxi.com` / `123456`
