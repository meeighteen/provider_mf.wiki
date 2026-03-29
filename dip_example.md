# Inyeccion de dependencias: ejemplo

## Contexto:
La implementación inicial instanciaba directamente EmailSender dentro de OrderService, generando un acoplamiento fuerte que dificultaba el testing, la extensión y el mantenimiento del código.

## Problema:
**El acoplamiento directo a EmailSender generaba los siguientes inconvenientes:**
Imposible cambiar el canal de notificación (SMS, Slack, Push) sin modificar OrderService.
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

## Decisión
Se aplicó el Principio de Inversión de Dependencias (DIP) introduciendo una interfaz INotificationService como abstracción entre los módulos de alto y bajo nivel. Ningún módulo de negocio conoce las implementaciones concretas.

### La abstracción

```
interface INotificationService {
  send(recipient: string, message: string): void;
}
```

### Implementaciones concretas

```
class EmailNotificationService implements INotificationService {
  private static _instance: EmailNotificationService | null = null;
  private constructor() {}
  static getInstance(): EmailNotificationService {
    if (!this._instance) this._instance = new EmailNotificationService();
    return this._instance;
  }
  send(recipient: string, message: string): void {
    console.log(`Email → ${recipient}: ${message}`);
  }
}
```

### Order Service desacoplado
```
class OrderService {
  constructor(private _notifier: INotificationService) {}


  placeOrder(orderId: string, recipient: string): void {
    this._notifier.send(recipient, `Orden ${orderId} confirmada`);
  }
  cancelOrder(orderId: string, recipient: string): void {
    this._notifier.send(recipient, `Orden ${orderId} cancelada`);
  }
}
```

### Container de inyeccion sin librerias (basico)

```
class Container {
  private registry = new Map<string, unknown>();
  register<T>(token: string, instance: T): void {
    this.registry.set(token, instance);
  }
  resolve<T>(token: string): T {
    const instance = this.registry.get(token);
    if (!instance) throw new Error(`No registrado: ${token}`);
    return instance as T;
  }
}
```
### InitServices():
Esta funcion crea la instancia del contenedor y registra las dependencias del servicio implementado con INotificationService. Asi es posible registrar dos implementaciones. Una para notificaciones con SMS y la otra con Email. Sin embargo, ambas comparten la misma clase abstracta en su implementacion (INotificationService). De esta forma se cumple el patron de inyeccion de dependencias (DIP).
```
const initServices = () => {
  const container = new Container();
  container.register<INotificationService>(
    "emailNotifier", EmailNotificationService.getInstance()
  );
  container.register<INotificationService>(
    "smsNotifier", new SmsNotificationService()
  );
  return container;
};
```

## Consecuencias
### Positivas
- OrderService desconoce completamente Email, SMS o cualquier implementación concreta.
- Agregar un nuevo canal solo requiere crear una clase e registrarla en el container — sin tocar código existente.
- La composición raíz en bootstrap.jsx inicializa todos los servicios antes del primer render de React.
### Compensaciones
- Se introduce una capa adicional de indirección que requiere conocer el patrón DIP.
- El container casero no resuelve dependencias transitivas automáticamente — deben registrarse en orden.



