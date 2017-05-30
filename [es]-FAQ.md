> Esta página también está traducida al: [[German|[de] FAQ]], [[Serbian|[sr] ЧПП]], [[Spanish|[es] FAQ]]

* [¿Cómo puedo usar Kontalk en más de un dispositivo?](#how-can-i-use-kontalk-on-more-then-one-device)
* [¿Se almacenarán los datos personales en el servidor?](#will-you-store-any-personal-data-on-server)
* [¿Cuál es la clave personal?](#what-is-the-personal-key)
* [Puedo ver un estado en la línea bajo el nombre de una conversación abierta, "activo", "en línea" ... ¿qué significan?](#i-can-see-an-online-status-under-the-name-of-an-open-conversation-active-online-what-do-they-mean)
* [¿Es posible cambiar el nombre que elegí en el registro?](#is-it-possible-to-change-the-name-i-chose-on-registration)
* [¿Se entregarán mensajes a usuarios fuera de línea?](#will-messages-be-delivered-to-offline-users)
* [¿Es posible usar una cuenta XMPP/jabber preexistente de la forma username@jabberservice.com con los clientes de Kontalk?](#is-it-possible-to-use-a-pre-existing-xmppjabber-account-of-the-form-usernamejabberservicecom-with-kontalk-clients)
* [¿Puedo chatear con los contactos normales de XMPP/Jabber?](#can-i-chat-with-plain-xmppjabber-contacts)

## ¿Cómo puedo usar Kontalk en más de un dispositivo?
Usted tiene que transferir su llave personal de su dispositivo actual al nuevo. Más información en [[este tutorial|Export personal key to another device]].

## ¿Se almacenarán los datos personales en el servidor?
Su clave pública se almacena en nuestros servidores, que es la parte pública de su clave (de ahí el nombre). Se utiliza para autenticar y cifrar sus mensajes. La única información almacenada en la clave pública es el nombre que elija en el registro. Usted puede poner el nombre que mas le guste ahí.
Además, la lista de contactos se guarda del lado del servidor.

Su número de teléfono [[hashed|https://en.wikipedia.org/wiki/Cryptographic_hash_function]] es su ID de Kontalk y visible públicamente en toda la red.
## ¿Cuál es la clave personal?
Escribimos [[una página explicandolo|La clave personal]].

## Puedo ver un estado en la línea bajo el nombre de una conversación abierta, "activo", "en línea" ... ¿qué significan?
Utilizamos tres formas de mostrar un estado de usuario:

* **activo**: La aplicación está actualmente en uso.
* **en línea**: La aplicación está conectada al servidor. Por ejemplo, porque llegó una notificación push.  **en línea** no significa necesariamente que Kontalk se esté utilizando en este momento. Después de 30 segundos de usar la aplicación o después de apagar la pantalla, los usuarios entran en este estado hasta que la aplicación se desconecta automáticamente.
* **visto [hace tiempo]**: Este estado se muestra cuando el usuario se desconecta automáticamente por inactividad.

## ¿Es posible cambiar el nombre que elegí en el registro?
Técnicamente lo es, pero aún no se ha implementado en Kontalk. Actualmente, la única forma de cambiar su nombre es eliminar su cuenta (Menu > Ajustes > Eliminar su cuenta) y  registrarse nuevamente. Pero recuerde que ¡cada nuevo registro genera un costo para la red (comunidad) debido a los SMS que debemos enviar para verificación!

## ¿Se entregarán mensajes a usuarios fuera de línea?
Sí. Específicamente, nuestro servidor (ésto depende del servidor en este caso) mantiene mensajes durante un tiempo máximo de 7 días. Se borrarán cuando expiren o cuando se entreguen.

## ¿Es posible usar una cuenta XMPP/jabber preexistente de la forma username@jabberservice.com con los clientes de Kontalk?
No. Siempre tiene que registrar un número de teléfono válido para usar los clientes de Kontalk. Véase también en el [hilo de nuestro foro.](https://forum.kontalk.org/t/why-phone-numbers-only/189)

## ¿Puedo chatear con los contactos normales de XMPP/Jabber?
Sí. Puede agregar cualquier contacto XMPP desde [cliente de escritorio] (https://github.com/kontalk/desktopclient-java/releases) simplemente ingresando su JID y comenzando a chatear inmediatamente. Después de sincronizar la lista de contactos, éstos también estarán disponibles en la aplicación para Android.