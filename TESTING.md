# Guía de Pruebas Unitarias - HuertoHogar

Este documento explica cómo ejecutar y crear pruebas unitarias para el proyecto HuertoHogar.

## Tecnologías de Testing

El proyecto incluye dos frameworks de testing:

1. **Jest** (por defecto con Create React App)
2. **Karma + Jasmine** (configurado adicionalmente)

## Pruebas Implementadas

### 1. Componentes

#### Header Component (`Header.spec.js`)

- ✓ Renderiza el logo de HuertoHogar
- ✓ Muestra el enlace de Login cuando no hay usuario
- ✓ Muestra el nombre del usuario cuando está autenticado
- ✓ Muestra el contador del carrito correctamente
- ✓ Tiene enlaces de navegación principales

#### Footer Component (`Footer.spec.js`)

- ✓ Renderiza el nombre de la empresa
- ✓ Muestra la misión de la empresa
- ✓ Tiene enlaces rápidos
- ✓ Muestra información de contacto
- ✓ Muestra el año actual en el copyright

### 2. Datos

#### Products Data (`products.spec.js`)

- ✓ Tiene productos definidos
- ✓ Tiene categorías definidas
- ✓ Cada producto tiene las propiedades requeridas
- ✓ Verifica productos específicos (FR001, VR001)
- ✓ Todos los precios son números positivos
- ✓ Todos los stocks son números no negativos
- ✓ Tiene exactamente 4 categorías
- ✓ Tiene al menos 9 productos

### 3. Utilidades

#### Cart Utilities (`cartUtils.spec.js`)

- ✓ Calcula el subtotal correctamente
- ✓ Retorna 0 para un carrito vacío
- ✓ Cobra envío para compras menores a $20,000
- ✓ Envío gratis para compras de $20,000 o más
- ✓ Calcula el total con y sin envío
- ✓ Formatea precios correctamente
- ✓ Valida items de carrito

#### Auth Utilities (`authUtils.spec.js`)

- ✓ Valida emails correctos
- ✓ Rechaza emails inválidos
- ✓ Valida contraseñas de al menos 6 caracteres
- ✓ Rechaza contraseñas muy cortas
- ✓ Valida números de teléfono chilenos
- ✓ Guarda usuario en localStorage
- ✓ Elimina usuario de localStorage al cerrar sesión

### 4. Aplicación Principal

#### App Component (`App.spec.js`)

- ✓ Renderiza sin errores
- ✓ Renderiza el Header
- ✓ Renderiza el Footer
- ✓ Tiene el contenido principal
