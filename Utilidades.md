## Comandos para la base de datos PostgreSQL:

- Crear usuario:   
`CREATE USER travelmate WITH password 'tRaV€lMAt€_$tRoNg';`
- Listar base de datos:   
`\l`
- Borrar base de datos:   
`DROP DATABASE travelmate;`
- Borrar base de datos con sesiones activas:   
`SELECT pg_terminate_backend (pg_stat_activity.pid) FROM pg_stat_activity WHERE pg_stat_activity.datname = 'travelmate';`   
`DROP DATABASE travelmate;`
- Crear base de datos:   
`CREATE DATABASE travelmate WITH owner travelmate;`