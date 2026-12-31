# rama-i18n

Módulo Maven reutilizable de internacionalización (i18n) para proyectos **Quarkus** (Java 21), pensado para integrarse como dependencia en `kauro-seguros`.

## Estructura del proyecto

```text
rama-i18n/
├── pom.xml
├── src/main/java/com/rama/i18n/
│   ├── dto/
│   │   └── TextosPantallaDto.java      # Record de respuesta con idioma solicitado, resuelto y mapa de textos
│   ├── entity/
│   │   └── TextoI18n.java              # Entidad JPA mapeada a la tabla i18n_texto
│   ├── repository/
│   │   └── TextoI18nRepository.java    # Repositorio Panache para consultas de textos activos
│   ├── resource/
│   │   └── I18nResource.java           # Endpoint REST GET /api/textos/{pantalla}?lang=es
│   └── service/
│       └── I18nService.java            # Lógica i18n con fallback a "es" y caché Caffeine
├── src/main/resources/
│   ├── META-INF/
│   │   └── microprofile-config.properties
│   └── db/migration/i18n/
│       └── V202601010001__i18n_create_table_i18n_texto.sql
└── src/test/java/com/rama/i18n/
    ├── resource/
    │   └── I18nResourceTest.java
    └── service/
        └── I18nServiceTest.java
```

## Características principales

- **Descubrimiento automático con Jandex**: el plugin `jandex-maven-plugin` genera `META-INF/jandex.idx` al compilar para que Quarkus descubra automáticamente los beans CDI, entidades JPA y recursos REST al importar el JAR.
- **Fallback al idioma `"es"`**:
  - Si `lang` es nulo o está en blanco, se utiliza `"es"`.
  - Si el idioma solicitado no tiene registros para la pantalla, se devuelve el conjunto en `"es"` con `idiomaResuelto = "es"`.
  - Si el idioma solicitado tiene traducciones parciales, las claves faltantes se completan con `"es"` manteniendo `idiomaResuelto` con el idioma solicitado.
- **Caché integrada**: `I18nService.obtenerTextosPantalla` utiliza `@CacheResult(cacheName = "i18n-textos-pantalla")` y expone `limpiarCache()` anotado con `@CacheInvalidateAll`.
- **Migraciones Flyway aisladas**: los scripts SQL residen en `db/migration/i18n/` con versionado por timestamp (`V202601010001__i18n_...`) para evitar colisiones con las migraciones `V1__`, `V2__`, etc. del proyecto principal.

## Requisitos

- Java 21
- Maven 3.9+

## Ejecución de tests e instalación local

Ejecutar los tests unitarios (JUnit 5 + Mockito):

```bash
mvn test
```

Instalar el artefacto en el repositorio Maven local (`~/.m2/repository`):

```bash
mvn clean install
```

## Integración en `kauro-seguros`

### 1. Añadir la dependencia en `pom.xml`

```xml
<dependency>
    <groupId>com.rama</groupId>
    <artifactId>rama-i18n</artifactId>
    <version>dev-0.0-SNAPSHOT</version>
</dependency>
```

### 2. Configurar Flyway en `application.properties`

Para ejecutar las migraciones de `rama-i18n` junto con las de `kauro-seguros` sin colisiones:

```properties
quarkus.flyway.locations=db/migration,db/migration/i18n
quarkus.flyway.out-of-order=true
```

### 3. Sobrescribir configuración de caché (opcional)

El módulo aporta valores por defecto en `META-INF/microprofile-config.properties`. Puedes sobrescribirlos en el `application.properties` de `kauro-seguros`:

```properties
quarkus.cache.caffeine."i18n-textos-pantalla".expire-after-write=30M
quarkus.cache.caffeine."i18n-textos-pantalla".maximum-size=1000
```

## Endpoint base

```http
GET /api/textos/{pantalla}?lang=es
```

### Ejemplo de respuesta (`200 OK`)

```json
{
  "pantalla": "login",
  "idiomaSolicitado": "en",
  "idiomaResuelto": "en",
  "textos": {
    "titulo": "Sign in",
    "boton.entrar": "Entrar"
  }
}
```

Si `pantalla` es inválida o está vacía, responde `400 Bad Request`:

```json
{
  "error": "El parámetro 'pantalla' es obligatorio"
}
```
