# Prototipo NoSQL de reseñas y negocios

Modelo documental de MongoDB para practicar el diseño de una plataforma de recomendaciones locales. El script carga datos sintéticos y demuestra consultas, agregaciones, actualizaciones e índices.

## Ejecutar en una instancia de pruebas

Instala MongoDB Community Server 8.2 o posterior y MongoDB Shell (`mongosh`) 2.8 o posterior. Inicia un servidor local y ejecuta desde la raíz del repositorio:

```bash
mongosh "mongodb://127.0.0.1:27017/yelp_db" --file No_relational_prototype.js
```

El script reinicia `business`, `user`, `review` y `checkin_bucket` en `yelp_db` al comenzar. Usa una instancia de pruebas dedicada.

## Diseño documental

| Colección | Unidad de registro | Forma de acceso |
| --- | --- | --- |
| `business` | Un negocio | Ubicación, horarios y atributos embebidos |
| `user` | Una cuenta | Identificadores de amigos y años de experiencia en arreglos |
| `review` | Una reseña | Referencias a `business_id` y `user_id` para consultas por negocio o usuario |
| `checkin_bucket` | Un negocio y un trimestre | Agrega el total y conserva horas pico y eventos en un documento por período |

El script crea tres negocios, cuatro usuarios, cinco reseñas y tres documentos de registro por trimestre. Los ejemplos muestran filtros por ubicación y calificación, consultas de reseñas y agregaciones de visitas. También crean índices por categoría, calificación y ubicación. El índice compuesto único de visitas usa `business_id` y `period`.

## Verificar el resultado

```bash
mongosh "mongodb://127.0.0.1:27017/yelp_db" --eval "printjson([db.business.countDocuments(), db.user.countDocuments(), db.review.countDocuments(), db.checkin_bucket.countDocuments()])"
```

El resultado esperado es `[3, 4, 5, 3]`. Durante la ejecución se imprimen consultas, cambios de documentos y los índices creados.

## Referencias

- [Yelp Open Dataset](https://www.yelp.com/dataset), referencia del dominio para los datos sintéticos.
- [Scripts de MongoDB Shell](https://www.mongodb.com/es/docs/mongodb-shell/write-scripts/).
- [Licencia MIT](LICENSE).
