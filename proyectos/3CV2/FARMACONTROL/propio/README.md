# Original project · FARMACONTROL

<p>
  <a href="#partial-1"><img alt="Partial 1" src="https://img.shields.io/badge/Partial%201-6F1D46?style=for-the-badge"></a>
  <a href="#partial-2"><img alt="Partial 2" src="https://img.shields.io/badge/Partial%202-6F1D46?style=for-the-badge"></a>
  <a href="#partial-3"><img alt="Partial 3" src="https://img.shields.io/badge/Partial%203-6F1D46?style=for-the-badge"></a>
  <a href="../README.md"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-116466?style=for-the-badge"></a>
</p>

A pharmacy management system for the person in charge of a pharmacy. It manages products, categories, manufacturers, batches with expiration dates, purchases and sales.

## Run and verify

- **Tested environment.** HTML, CSS and JavaScript interface, Python FastAPI backend, PostgreSQL 16 database, web service on Render, and database on Supabase.
- **Setup.** Follow [DESPLIEGUE.md](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/DESPLIEGUE.md). Credentials stay in environment variables.
- **Source.** [Repository at the submitted revision](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/tree/e2733ee36919c73205647807e5ecef973f0d787a).
- **Public application.** [FARMACONTROL](https://practica2-base-de-datos.onrender.com/)

### Local setup

```powershell
git clone https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos.git
cd Practica2-Base-de-Datos
git checkout e2733ee36919c73205647807e5ecef973f0d787a
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Configure your own database in \.env using the [sample configuration](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/.env.example). Follow the [deployment guide](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/DESPLIEGUE.md). Start the app with `uvicorn backend.main:app --reload --port 8000` and open `http://localhost:8000`.

## Partial 1

- **Project idea.** Manage a pharmacy catalog, stock by batch and expiration date, purchases and sales for the person in charge of the pharmacy.
- **Models.** [ER](docs/img/parcial-1/Modelo-ER.png), [EER](docs/img/parcial-1/Modelo-EER.png), [relational model](docs/img/parcial-1/Modelo-relacional.png), and [schema script](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/esquema.sql).
- **Published landing page.** [Screenshot](docs/img/parcial-1/landing-page.png).

### Evidence for Partial 1

| Screenshot | What it verifies |
| --- | --- |
| [ER diagram](docs/img/parcial-1/Modelo-ER.png) | Entities and relationships |
| [EER diagram](docs/img/parcial-1/Modelo-EER.png) | Extended model |
| [Relational model](docs/img/parcial-1/Modelo-relacional.png) | Relational schema |
| [Landing page](docs/img/parcial-1/landing-page.png) | Published introductory page |

## Partial 2

- **Public application.** [Open FARMACONTROL](https://practica2-base-de-datos.onrender.com/). The browser accesses the FastAPI frontend/backend on Render through HTTPS; PostgreSQL 16 runs on Supabase.
- **Architecture.** [Deployment diagram](docs/arquitectura-despliegue.svg).
- **Registration evidence.** [Public application](docs/img/parcial-2/app-publica-inio.png), [registration form](docs/img/parcial-2/Registro-formulario.png), [backend connection](docs/img/parcial-2/conexion-backend-bd.png), and [SELECT with the stored test record](docs/img/parcial-2/prueba-registro.png).
- **Design evidence.** [Normalization](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/practica%206_8/normalizacion.md), [relational algebra and SQL](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/practica%206_8/algebra.md), and [migrations](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/tree/e2733ee36919c73205647807e5ecef973f0d787a/practica4/migraciones).

### Evidence for Partial 2

| Screenshot | What it verifies |
| --- | --- |
| [Public application](docs/img/parcial-2/app-publica-inio.png) | Public entry screen |
| [Registration form](docs/img/parcial-2/Registro-formulario.png) | Test submission |
| [Backend connection](docs/img/parcial-2/conexion-backend-bd.png) | Connection with credentials hidden |
| [SELECT](docs/img/parcial-2/prueba-registro.png) | Stored test record |

Architecture diagram: [separate evidence](docs/arquitectura-despliegue.svg).

## Partial 3

- **Finished application.** [Public application](https://practica2-base-de-datos.onrender.com/) · [Submitted source](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/tree/e2733ee36919c73205647807e5ecef973f0d787a).
- **Reproduction and practices.** [Practices 9–11](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/tree/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11) · [Queries](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/consultas.md) · [Triggers](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/disparadores.md) · [Procedures](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/procedimientos.md) · [Performance](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/rendimiento.md).
- **Final models.** [Schema](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/esquema.sql) · [Migrations](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/tree/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/Migraciones).

### Evidence for Partial 3

| Screenshot | What it verifies |
| --- | --- |
| [Products](docs/img/parcial-3/app-mejoras-productos.png) | Product catalog |
| [Batches](docs/img/parcial-3/app-mejoras-lotes.png) | Batch and expiration management |
| [Initial panel](img/parcial3/panel-inicio.png) | Final application dashboard |
| [Purchase form](img/parcial3/compras-formulario.png) | Purchase registration through the application |
| [Sales panel](img/parcial3/panel-ventas.png) | Sales management and application results |

Technical evidence: [API validation](docs/img/parcial-3/validacion-errores-api.png), [indexes and view](docs/img/parcial-3/esquema-mejoras-sql.png), and [query plan](docs/img/parcial-3/consulta-optimizada-explain.png).

Demo video: [Watch on YouTube](https://youtu.be/Csw7lIiGwYI).

## Contributions and credits

| Team member | GitHub | Contribution |
| --- | --- | --- |
| Valeria Altamirano | [@ValeAR1](https://github.com/ValeAR1) | Assigned-project setup and queries 17–19 |
| David García | [@DaichiMercer](https://github.com/DaichiMercer) | Queries 14–16 |
| Angela Roldán | [@AngelaItzelRoldan](https://github.com/AngelaItzelRoldan) | Queries 20–22 |

Catalog data from COFEPRIS and prices from PROFECO; sales data are generated. Generative AI was used to draft and organize documentation.
