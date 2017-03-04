> Esta página también está traducida al: [[German|[de]-Der-persönliche-Schlüssel]], [[Serbian|[sr] Лични кључ]], [[Spanish|[es]-La clave personal]]

## ¿Cuál es la clave personal?
A través de Kontalk debes haber leído algo sobre una *clave personal*, huellas dactilares, información de identidad y otras cosas así.

Después de décadas usando un nombre de usuario y contraseña para identificarnos, estas herramientas han quedado obsoletas: los vectores de ataque se vuelven cada día más complejos, por lo que debemos utilizar formas más seguras para identificarnos unos a otros. **La criptografía de clave pública** nos ayuda.

## Criptografía de clave pública en pocas palabras
La criptografía de clave pública es una forma relativamente reciente de cifrado. Se trata de dos claves, una secreta (la clave privada, que debe mantenerse en secreto en todo momento) y una pública (la clave pública, que puede y debe propagarse).

**La clave pública** es utilizada por los remitentes para **cifrar** los mensajes destinados a ti. 
**La clave privada** es utilizada solamente por ti para **descifrar** los mensajes.

De esta manera, no tienes que compartir un secreto (por ejemplo, una contraseña común) con tus amigos.

## ¿Cómo ayuda esto a la identificación mutua?
Una clave personal se identifica mediante un número único, denominado **fingerprint**. Debido a que este número es muy largo, se convierte en base hexadecimal y se divide en bloques para facilitar su lectura:

**37D0 E678 CDD1 9FB9 B182  B380 4C95 39B4 01F8 229C**

Cuando recibes una invitación de un usuario que quiere chatear, Kontalk te muestra una huella dactilar como esa. Con el fin de verificar que el usuario es realmente quien él/ella pretende ser, tendrás que comunicarse con él/ella a través de algún otro canal (por ejemplo, teléfono o cara a cara) y asegúrarte de que la huella digital coincide (puedes ver su "fingerprint" en la pantalla principal de Kontalk seleccionando Menú>Mi clave personal).