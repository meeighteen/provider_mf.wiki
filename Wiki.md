# Contexto:
La implementación inicial instanciaba directamente EmailSender dentro de OrderService, generando un acoplamiento fuerte que dificultaba el testing, la extensión y el mantenimiento del código.

## Problema:
**El acoplamiento directo a EmailSender generaba los siguientes inconvenientes:**
Imposible cambiar el canal de notificación (SMS, Slack, Push) sin modificar OrderService.
Los tests requerían infraestructura real de email, haciendo el suite lento y frágil.
Agregar nuevos canales implicaba modificar clases existentes, violando Open/Closed.
La configuración quedaba hardcodeada dentro de la clase de negocio.

## Solucion:
Se aplicó el Principio de Inversión de Dependencias (DIP) introduciendo una interfaz INotificationService como abstracción entre los módulos de alto y bajo nivel. Ningún módulo de negocio conoce las implementaciones concretas.



### Legacy Flow
```
OrderService instantiation
    ↓
Creates EmailSender internally (hard-coded)
    ↓
Uses EmailSender directly
    ↓
Tightly coupled → Hard to change behavior
```



### DIP Flow
```
initServices() called once
    ↓
Container registers all service implementations
    ↓
Services retrieved via container.resolve()
    ↓
Loosely coupled → Easy to swap implementations
```