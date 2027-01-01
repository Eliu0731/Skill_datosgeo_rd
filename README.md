# Fuentes de datos públicos: República Dominicana y mundo

Skill que le indica a un modelo de IA **dónde está cada dato de acceso público**, cómo pedirlo y cómo citarlo. No contiene los datos: el modelo los consulta en el servicio original.

## Contenido

| Archivo | Qué es |
|---|---|
| `fuentes-datos-publicos/SKILL.md` | Índice por necesidad y reglas de uso |
| `fuentes-datos-publicos/references/rd.md` | República Dominicana: límites, censo, minería, parcelas, mapas topográficos y geológicos, ambiente, agua, sismos, portales del Gobierno |
| `fuentes-datos-publicos/references/mundo-base.md` | Mapa base, calles, edificios, población, nombres, catálogos, portales de países |
| `fuentes-datos-publicos/references/mundo-terreno-clima.md` | Relieve, suelos, clima, agua, geología, peligros |
| `fuentes-datos-publicos/references/mundo-satelite-naturaleza.md` | Satélite, radar, cobertura del suelo, bosques, especies |
| `fuentes-datos-publicos.skill` | La misma skill empaquetada en un solo archivo (ZIP) |

## Cómo usarla

- **Claude:** sube `fuentes-datos-publicos.skill` donde administras tus skills, si tu cuenta u organización lo permite.
- **Otros modelos:** entrégales `SKILL.md` y el archivo de `references/` que necesiten.

Las referencias mencionan entre paréntesis las herramientas del complemento de QGIS [complemento_QgisIA](https://github.com/Eliu0731/complemento_QgisIA). Sin el complemento, las direcciones se usan tal cual.

## Estado de las direcciones

Comprobadas el **1 de enero de 2027** desde República Dominicana. Las marcas (`OK`, `responde`, `falló`, `clave`, `navegador`) se explican en `SKILL.md`. `responde` significa que la dirección contestó, no que se descargaron datos.

No es un inventario de todo lo que existe. Cada fuente tiene su propia licencia y sus condiciones: revísalas y cita a quien produce el dato.

Si editas los archivos de la skill, vuelve a generar el `.skill`.
