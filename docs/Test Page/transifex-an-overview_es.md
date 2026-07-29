---
title: 'Transifex: Una visión general'
deprecated: false
hidden: false
metadata:
  robots: índice
---
DATOS DE DEMOSTRACIÓN

Transifex es una plataforma de localización en la nube y un sistema de gestión de traducciones (TMS) diseñado para ayudar a desarrolladores y creadores de contenido a gestionar la traducción de su software, sitios web, aplicaciones y contenido digital. Funciona como un centro neurálgico para la localización continua, optimizando el flujo de trabajo entre desarrolladores, gestores de producto y traductores.

## Características principales

- **Localización continua:** Se integra a la perfección con los ciclos de desarrollo (Agile/CI/CD), lo que permite traducir las cadenas de texto en cuanto se suben a un repositorio.
- **Memoria de traducción (MT):** Una base de datos que almacena cadenas de texto previamente traducidas. Si aparece una cadena similar, la MT sugiere la traducción anterior, lo que garantiza la coherencia y ahorra tiempo y costes.
- **Glosario:** Garantiza que la terminología de la marca y los términos técnicos específicos se traduzcan de forma coherente en todos los idiomas.
- **Integraciones:** Ofrece integraciones sólidas con plataformas populares como GitHub, Bitbucket, GitLab, Jira, Slack, WordPress y Figma.
- **Interfaz de línea de comandos (CLI) y API:** Proporciona herramientas para que los desarrolladores automaticen la carga de archivos fuente y la descarga de archivos traducidos directamente desde su terminal o scripts.
- **Edición en contexto:** Los traductores pueden ver cómo se verán sus traducciones en la página web o aplicación real, lo que reduce los errores de diseño y proporciona contexto.
- **Herramientas de colaboración:** Permite a los equipos comunicarse, dejar comentarios y gestionar equipos de traducción (tanto internos como externos) directamente dentro de la plataforma.

## Casos de uso comunes

1. **Localización de software y aplicaciones:** Traducción de interfaces de usuario para aplicaciones de escritorio, móviles (iOS/Android) y web.
2. **Traducción de sitios web:** Gestión de contenido multilingüe para sitios web corporativos, tiendas de comercio electrónico y blogs.
3. **Localización de videojuegos:** Adaptación de videojuegos para audiencias internacionales.
4. **Documentación:** Traducción de centros de ayuda, manuales de usuario y documentación de API.

## Cómo funciona (flujo de trabajo típico)

1. **Extracción:** Los desarrolladores extraen cadenas de texto de su código y las guardan en archivos de recursos (por ejemplo, JSON, YAML, PO, XML).
2. **Envío:** Estos archivos se cargan en Transifex (a menudo automáticamente a través de la CLI o la integración con GitHub).
3. **Traducción:** Los traductores y revisores trabajan con las cadenas de texto dentro de la interfaz web de Transifex.
4. **Extracción:** Una vez aprobados, los archivos de recursos traducidos se incorporan de nuevo al código fuente.
5. **Implementación:** La aplicación se implementa con los nuevos idiomas disponibles.

<br />