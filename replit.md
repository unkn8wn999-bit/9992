# Venice Alberic - Sitio Web

## Descripción General
Sitio web para el restaurante Venice Alberic ubicado en Alberic, Valencia. El sitio presenta información sobre el restaurante, menú, horarios y contacto.

## Estructura del Proyecto
- **index.html**: Página principal con galería, información del restaurante y mapa
- **menu.html**: Página del menú con imágenes de los platos
- **contact.html**: Página de contacto con información de horarios y ubicación
- **privacy.html**: Política de privacidad
- **404.html**: Página de error

## Tecnologías
- HTML5
- CSS3 (con variables CSS personalizadas)
- JavaScript vanilla
- Python (servidor de desarrollo)

## Servidor de Desarrollo
El proyecto usa un servidor HTTP simple en Python:
- Puerto: 5000
- Host: 0.0.0.0
- Cache control configurado para desarrollo

## Colores del Tema
- **Amarillo GTA** (--yellow-gta): Color principal para títulos y elementos destacados
- **Rosa GTA** (--pink-gta): Color secundario para acentos y enlaces especiales
- Esquema de colores inspirado en GTA San Andreas

## Características Personalizadas
- Footer centrado con año dinámico actualizado automáticamente
- Sin animaciones de scroll (AOS eliminado para mejor rendimiento)
- Sin efectos glow para un diseño más limpio
- Galería de imágenes del menú con navegación externa
- Números de teléfono sin color azul por defecto en móviles
- Botón de menú móvil en amarillo
- Sección "Encuéntranos en Alberic" con título y marco rosa
- Footer con esquema de colores personalizado:
  - Teléfono en amarillo
  - Sección "Enlaces" en rosa
- Cuadro de dirección en rosa (borde y texto)
- Segunda imagen del menú con borde rosa

## Deployment
- Tipo: Autoscale
- Comando: `python server.py`
- Optimizado para sitios web estáticos

## Archivos CSS Principales
- **reset.css**: Reset de estilos CSS
- **globalStyles.css**: Estilos globales y variables
- **components.css**: Componentes reutilizables (nav, footer, botones)
- **home.css**: Estilos de la página principal
- **menu.css**: Estilos de la página del menú
- **cookies.css**: Estilos del banner de cookies
- **image-gallery.css**: Estilos de la galería de imágenes
- **mobile-phone-fix.css**: Ajustes específicos para colores personalizados

## Información de Contacto
- **Teléfono**: +34 634 80 97 87
- **Dirección**: Cam. Misana, 12, Alberic, Valencia
- **Horario**: Sábados 8PM - 3AM
- **Facebook**: Venice Food Music Alberic
- **Instagram**: @venice_alberic

## Última Actualización
Noviembre 2025
