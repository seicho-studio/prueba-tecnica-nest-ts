# Prueba Técnica - Backend NestJS

## Descripción

Este es un proyecto base de backend desarrollado con NestJS y TypeScript. El objetivo de esta prueba técnica es evaluar tu capacidad para trabajar de forma independiente, resolver problemas y extender funcionalidades sobre una base existente.

## Estructura del Proyecto

```
src/
├── controllers/     # Controladores de la API
├── services/        # Lógica de negocio
├── utils/           # Utilidades y helpers
├── interfaces/      # Interfaces y tipos TypeScript
├── dto/            # Data Transfer Objects
├── entities/        # Entidades de base de datos
├── app.module.ts    # Módulo principal
└── main.ts          # Punto de entrada de la aplicación
```

## Instalación y Ejecución

1. Instalar dependencias:
```bash
npm install
```

2. Ejecutar en modo desarrollo:
```bash
npm run start:dev
```

3. La aplicación estará disponible en: `http://localhost:3000`

## Endpoints Disponibles

- `GET /` - Mensaje de bienvenida
- `GET /health` - Estado de salud de la aplicación

## Tareas a Realizar

### Objetivo Principal
Extender este backend básico con funcionalidades adicionales que demuestren tu capacidad técnica.

### Requisitos Técnicos
- Mantener la estructura de carpetas existente
- Seguir las reglas de ESLint configuradas
- Usar TypeScript correctamente
- Implementar validaciones apropiadas
- Documentar tu código cuando sea necesario

### Sugerencias de Funcionalidades (elige al menos 2-3)
1. **Sistema de Usuarios**
   - CRUD completo de usuarios
   - Autenticación JWT
   - Validación de datos con class-validator

2. **API de Productos**
   - Gestión de productos con categorías
   - Filtros y búsqueda
   - Paginación

3. **Sistema de Notificaciones**
   - Envío de emails
   - Webhooks
   - Logs de actividad

4. **Integración Externa**
   - Consumir API externa
   - Cache con Redis
   - Rate limiting

5. **Base de Datos**
   - Configurar TypeORM o Prisma
   - Migraciones
   - Relaciones entre entidades

## Reglas de Desarrollo

- **Variables en inglés**: Todas las variables, funciones y nombres deben estar en inglés
- **Sin comentarios innecesarios**: Solo agregar comentarios cuando sea estrictamente necesario
- **Código limpio**: Seguir las reglas de ESLint configuradas
- **Funciones pequeñas**: Máximo 20 líneas por función
- **Complejidad baja**: Máximo nivel de complejidad 5

## Uso de IA

**IMPORTANTE**: Puedes usar IA para ayudarte, pero debes ser capaz de explicar:
- Qué hace cada parte del código que generes
- Por qué elegiste esa implementación
- Cómo funciona la lógica de negocio
- Qué mejoras podrías hacer en el futuro

## Evaluación

Se evaluará:
- Calidad del código
- Arquitectura y organización
- Resolución de problemas
- Capacidad de explicar el código
- Independencia en el desarrollo
- Cumplimiento de requisitos técnicos

## Tiempo Estimado

Tienes **2-3 horas** para completar las tareas. Enfócate en la calidad sobre la cantidad.

## Entrega

1. Sube tu código a un repositorio Git
2. Incluye un archivo `SOLUTION.md` explicando:
   - Qué funcionalidades implementaste
   - Cómo ejecutar el proyecto
   - Decisiones técnicas importantes
   - Qué harías diferente en un proyecto real

¡Buena suerte! 🚀
