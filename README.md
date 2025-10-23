# FrontAppClima_BackMarcaAutosBlasServin
Frontend: Aplicación de Clima (Next.js + Jest) &amp; Backend: API REST de Marcas de Autos (.NET 8 + PostgreSQL + Docker + xUnit)
## Frontend – Aplicación de Clima
Objetivo:
Permitir al usuario ingresar el nombre de una ciudad y obtener su clima actual usando la API pública de [OpenWeatherMap](https://openweathermap.org/).
# Funcionalidades
- Campo de entrada para buscar por ciudad.  
- Botón de búsqueda con ejecución por clic o Enter.  
- Muestra temperatura, humedad y descripción del clima.  
- Manejo de errores cuando la ciudad no existe o hay fallas de red.  
- Pruebas unitarias con Jest y React Testing Library.  
- Cobertura de tests ≥ 80%.
# Stack Técnico
- Framework: Next.js 14 (React 18)
- Testing: Jest + React Testing Library
- HTTP Client: Fetch nativo
- Estilo: Inline simple (configurable con Tailwind o CSS Modules)
- Configuración de entorno: `.env.local` con la clave de OpenWeatherMap
# Ejecución local
cd frontend-weather-next
cp .env.local.example .env.local
# Coloca tu API key de OpenWeatherMap en NEXT_PUBLIC_OWM_KEY
npm install
npm run dev
### Ejecutar test:
npm test
npm run test:coverage

## Backend – API REST Marcas de Autos 
cd backend-marcas-autos
dotnet restore
# Funcionalidades
CRUD completo MarcasAutos
GET /api/MarcasAutos → lista todas las marcas (ordenadas por Id).
GET /api/MarcasAutos/{id} → obtiene una marca por Id.
POST /api/MarcasAutos → crea una marca.
PUT /api/MarcasAutos/{id} → actualiza una marca.
DELETE /api/MarcasAutos/{id} → elimina una marca.
Modelado de datos
Entidad: MarcaAuto { Id:int, Nombre:string }.
Índice único en Nombre para evitar duplicados.
Validación (FluentValidation)
Nombre obligatorio y máx. 120 caracteres.
Respuestas de error en formato de ValidationProblem (400).
Persistencia (EF Core + PostgreSQL)
DbContext configurado con Npgsql.
Migraciones soportadas (dotnet ef migrations …).
Seed inicial: Toyota, Ford, Volkswagen.
Testing (xUnit + EF InMemory)
Pruebas de controlador: listar, crear válido, crear inválido.
Objetivo de cobertura ≥ 70%.
Contenedores (Docker Compose)
Servicio postgres y servicio api (puerto 8080).
Conexión vía ConnectionStrings__Default (variables de entorno).
Observabilidad y DX
GET /health (comprobación simple).
Swagger habilitado en Development (/swagger).
Manejo de errores & códigos de estado
200 OK en lecturas/actualizaciones correctas.
201 Created en creación con Location.
400 BadRequest en validaciones fallidas.
404 NotFound cuando el recurso no existe.
204 NoContent en PUT/DELETE exitosos.
# Crear migraciones
dotnet tool install --global dotnet-ef
dotnet ef migrations add Init -p src/BackendApi -s src/BackendApi
dotnet ef database update -p src/BackendApi -s src/BackendApi
# Ejecutar la API
dotnet run --project src/BackendApi
# Ejecutar docker compose
docker compose up --build
# Ejecutar pruebas unitarias
dotnet test
# Servicios levantados:
API: http://localhost:8080
DB PostgreSQL: localhost:5432
Usuario: postgres
Password: postgres
Base de datos: autos
# Ejemplo creación de post
{
  "nombre": "Chevrolet"
}
