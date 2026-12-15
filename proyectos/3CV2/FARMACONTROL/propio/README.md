# FARMACONTROL


Semester 2027-1 · 3CV2 · IPN · ESCOM

A pharmacy management system for the person in charge of a pharmacy. It manages products, categories, manufacturers, batches with expiration dates, purchases and sales.

## Run and verify

- **Tested environment:** HTML, CSS and JavaScript interface, Python FastAPI backend, PostgreSQL 16 database, web service on Render and database on Supabase.
- **Setup:** Follow [DESPLIEGUE.md](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/DESPLIEGUE.md). Credentials stay in environment variables.
- **Public application:** [Farmacontrol](https://practica2-base-de-datos.onrender.com/)
- **Submitted source:** [Practica2-Base-de-Datos](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/tree/e2733ee36919c73205647807e5ecef973f0d787a)

## Partial 1

- **Project idea:** Manage a pharmacy catalog, stock by batch and expiration date, purchases and sales.
- **Models:** [ER](docs/img/parcial-1/Modelo-ER.png), [EER](docs/img/parcial-1/Modelo-EER.png), [relational model](docs/img/parcial-1/Modelo-relacional.png), and [schema script](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/esquema.sql).
- **Evidence:** [ER diagram](docs/img/parcial-1/Modelo-ER.png), [EER diagram](docs/img/parcial-1/Modelo-EER.png), [relational model](docs/img/parcial-1/Modelo-relacional.png), and [landing page](docs/img/parcial-1/landing-page.png).

## Partial 2

- **Public application:** [Farmacontrol](https://practica2-base-de-datos.onrender.com/)
- **Deployment architecture:** [arquitectura-despliegue.svg](docs/arquitectura-despliegue.svg)
- **Technical work:** [practices 9–11](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/tree/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11), [queries](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/consultas.md), [triggers](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/disparadores.md), [procedures](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/procedimientos.md), and [performance](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/rendimiento.md).

## Partial 3

- **Finished application:** [public application](https://practica2-base-de-datos.onrender.com/)
- **Submitted source:** [repository revision](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/tree/e2733ee36919c73205647807e5ecef973f0d787a)
- **Final models:** [schema](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/blob/e2733ee36919c73205647807e5ecef973f0d787a/esquema.sql) · [migrations](https://github.com/AngelaItzelRoldan/Practica2-Base-de-Datos/tree/e2733ee36919c73205647807e5ecef973f0d787a/Practicas%209-11/Migraciones)

### Evidence for Partial 3

| Screenshot | What it verifies |
| --- | --- |
| [Products](docs/img/parcial-3/app-mejoras-productos.png) | Product catalog |
| [Batches](docs/img/parcial-3/app-mejoras-lotes.png) | Batch and expiration management |
| [Initial panel](docs/img/parcial-3/panel-inicio.png) | Final application dashboard |
| [Purchase form](docs/img/parcial-3/compras-formulario.png) | Purchase registration through the application |
| [Sales panel](docs/img/parcial-3/panel-ventas.png) | Sales management and application results |

Technical evidence: [API validation](docs/img/parcial-3/validacion-errores-api.png), [indexes and view](docs/img/parcial-3/esquema-mejoras-sql.png), and [query plan](docs/img/parcial-3/consulta-optimizada-explain.png).

Demo video: [Watch on YouTube](https://youtu.be/Csw7lIiGwYI).

## Contributions and credits

| Team member | GitHub | Contribution |
| --- | --- | --- |
| Valeria Altamirano | [@ValeAR1](https://github.com/ValeAR1) | Assigned-project setup and queries 17–19 |
| David García | [@DaichiMercer](https://github.com/DaichiMercer) | Queries 14–16 |
| Angela Roldán | [@AngelaItzelRoldan](https://github.com/AngelaItzelRoldan) | Queries 20–22 |

Catalog data from COFEPRIS and prices from PROFECO; sales data are generated.
