# Experts Coding Learning Center
Principios de programación orientada a objectos (POO)

### Principios SOLID
Acrónimo de [5 principios](https://es.wikipedia.org/wiki/SOLID) en ingeniería de softare:
- [Responsabilidad única](https://es.wikipedia.org/wiki/Principio_de_responsabilidad_%C3%BAnica) (Single Responsability)
- [Clases Abiertas/Cerradas](https://es.wikipedia.org/wiki/Principio_de_abierto/cerrado) (Open/Close classes)
- [Sustitución de Liskov](https://es.wikipedia.org/wiki/Principio_de_sustituci%C3%B3n_de_Liskov) (Liskov Substitution)
- [Segregación de Interfaces](https://es.wikipedia.org/wiki/Principio_de_segregaci%C3%B3n_de_la_interfaz) (Interface Segregation)
- [Inyección de Dependencias](https://es.wikipedia.org/wiki/Inyecci%C3%B3n_de_dependencias) (Dependency Injection)

De estos 5 principios tienen especial relevancia los que se describen a continuación en este documento.

### Inyección de Dependencias
Es un patrón de diseño mediante el cual permitimos que una clase en la cual existe una dependencia a un componente, ésta dependencia sea establecida desde el exterior. Hay dos técnicas principales:
- Parámetros en el constructor de la clase.
- Propiedades de lectura y escritura (get y set).  

Además es habitual que ese componente del que se tiene dependencia cumpla cierto contrato, el cual usamos para establecer la dependencia. Esto nos será de utilidad para aplicar el principio de sustitución de Liskov.

P.Ej.: La clase EventMessageProcessor tiene una dependencia de MailClient.
- Partiendo de la definición:  
```csharp
Interface IMailClient { void SendMail(string recipient, string body); }
```
- MailClient implementará el interfaz IMailClient:  
```csharp
Class MailClient : IMailClient
{
  public SendMail(string recipient, string body)
  {
     //... Implementation ...
  }
}
```
- Finalmente el constructor de la clase EventMessageProcessor lo definiremos con el parámetro de la dependencia, para poder hacer uso de ella posteriormente:
```csharp
Class EventMessageProcessor
{
  public EventMessageProcessor(IMailClient mailClient)
  { //... Implementation ... }

  public void ProcessEvent(Event event)
  {
     mailClient.SendMessage(event.recipient, event.text);
  }
}
```
- El uso conjunto de las clases anteriores pordía ser el siguiente:
```csharp
   ...
var mailClient = new MailClient();
var processor = new EventMessageProcessor(mailClient);
processor.ProcessEvent(eventReceived);
   ...
```

### Inversión de Control
<https://github.com/castleproject/Windsor/blob/master/docs/ioc.md>  
<https://github.com/castleproject/Windsor/blob/master/docs/README.md>

### Recursos
[Patrones de Diseño](http://www.dofactory.com/net/design-patterns)