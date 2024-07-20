# SCRIPTS INSTRUCCIONES

http://kasyan.ho.ua/scripts_by_categories.html

https://www.typefi.com/resources/typesetting-treasure-trove/

## Enlace a pagina con scripts de Peter Kahrel
https://www.typefi.com/resources/typesetting-treasure-trove/
2
https://creativepro.com/files/kahrel/indesign/lists_indexes.html

## Instalador de scripts:
Inicio / Productos / Scripts / Instalación de scripts
Hay dos tipos de scripts: “Scripts regulares” y “Scripts de inicio”.
Clásicamente, los scripts son conjuntos de comandos que se invocan manualmente. El método exacto para invocar scripts varía de una aplicación a otra, pero generalmente se accede a ellos a través de un menú especial (como en Photoshop o Illustrator) o mediante un panel de scripts (como en InDesign). En CS5, tiene la opción adicional de utilizar nuestro panel Script Bay en todo Creative Suite.

### Los scripts de inicio 
Son scripts especiales que se ejecutan automáticamente al iniciar la aplicación. Pueden hacer cosas (en InDesign) como agregar elementos de menú o agregar "detectores de eventos" que realizan un procesamiento especial automáticamente en instancias específicas.

Instalación
Los scripts normales en InDesign se instalan colocándolos en la carpeta del Panel de scripts. La carpeta Scripts Panel reside dentro de otra carpeta llamada Scripts. En realidad, hay dos ubicaciones diferentes donde se pueden colocar los guiones. La carpeta del Panel de secuencias de comandos de la aplicación hace que las secuencias de comandos estén disponibles para todos los usuarios, mientras que la carpeta del Panel de secuencias de comandos del usuario hace que las secuencias de comandos estén disponibles solo para el usuario actual. Script Bay permite el uso de carpetas en cualquier lugar de su sistema de archivos.

Los scripts de inicio se ejecutan automáticamente al inicio si se colocan en una carpeta llamada "scripts de inicio" dentro de su carpeta Scripts. La carpeta de scripts de inicio debe residir dentro de la carpeta "Scripts", no en la carpeta "Panel de scripts".

### Encuentre sus carpetas de scripts
La forma más sencilla de revelar la ubicación de su carpeta Scripts (tanto la de la aplicación como la del usuario) es hacer clic con el botón derecho (o presionar Control y hacer clic en Mac) en la lista "Aplicación" y "Usuario" dentro del panel Scripts desde InDesign. La ubicación exacta del panel Scripts varía de una versión a otra, pero se encuentra en Ventana > Automatización o Ventana > Utilidades.

Script del instalador de scripts
El script Script Installer puede ayudar con el proceso de instalación. Instala el script en la ubicación de la aplicación, no en la ubicación del usuario.


-----

### Hexa muestras/swachets

El jueves, David Blatner me envió un correo electrónico preguntándome qué tan difícil sería crear un script que creara muestras en InDesign a partir de valores hexadecimales.

No fue demasiado difícil y resultó ser una buena distracción del trabajo "real"... 😉

Antes de seguir leyendo, ¡asegúrate de obtener el guión aquí!

No pude sentarme a trabajar en ello hasta el sábado por la noche, y el domingo por la tarde prácticamente había terminado. Pero utilicé bastantes funciones de secuencias de comandos interesantes a lo largo del camino...

David quería saber si sería posible piratear el cuadro de diálogo estándar Nueva muestra para agregar allí la capacidad de crear colores hexadecimales. Miré un poco el SDK para intentar encontrar esa respuesta. Llegué a la conclusión de que probablemente se podría hacer, pero las API relevantes no están realmente documentadas, por lo que requeriría una cantidad considerable de trabajo de ingeniería inversa para descubrir cómo hacerlo. No es un trabajo para “entre trabajos reales”… 😀

Una vez que esa opción estuvo disponible, no hubo ningún beneficio real en realizar el (¡considerable!) esfuerzo adicional de hacer este complemento como un complemento en lugar de un script.

David me pidió que incluyera un botón "Agregar" que permite la creación de muestras sin cerrar el cuadro de diálogo. Agregar muestras requiere modificar la aplicación o el modelo del documento. Los cuadros de diálogo de la interfaz de usuario del script son lo que se denomina "diálogos modales", lo que significa que impide que el usuario interactúe con la aplicación. Desafortunadamente, no sólo bloquea al usuario, sino también a la interfaz de secuencias de comandos. Script UI es una especie de ciudadano de segunda clase en comparación con los verdaderos complementos (que pueden cambiar cosas en la aplicación incluso cuando un diálogo modal está activo). De hecho, le pregunté a un ingeniero de Adobe por qué existe esta limitación. Los diálogos modales de Flash no tienen esta limitación. ¡La respuesta fue que probablemente fue un descuido! :(Quizás algún día se corrija ese descuido…

Bueno, volviendo al tema que nos ocupa: como necesitaba modificar cosas, necesitaba crear el diálogo como una “paleta” en lugar de un diálogo. Esto tiene el interesante efecto secundario de que puedes dejarlo abierto mientras continúas trabajando...

David me pidió que le ofreciera la posibilidad de capturar el color de primer plano actual en Photoshop. Esto puede parecer difícil, pero BridgeTalk lo hace bastante fácil. Este es todo el código necesario para hacer eso:

función getPhotoshopForeground ( ) { 
 var psColor ; 
 var bt =  nuevo BridgeTalk ; 
 por cierto. objetivo  =  'photoshop' ; 
 por cierto. cuerpo  =  "app.foregroundColor.rgb.hexValue;" ; 
 por cierto. onResult  =  function ( resObj )  { 
  if ( resObj. cuerpo ) { 
   d. updateAllValues ​​( resObj. cuerpo ) ; 
  } 
 } 
 por cierto. enviar ( ) ; 
}
La forma en que funciona este código es realmente muy simple:

Creamos un nuevo objeto BridgeTalk.
Fijamos el objetivo (Photoshop).
Le damos el código del cuerpo del objeto BridgeTalk. Este código se ejecutará dentro de Photoshop y como no asigné el resultado de esa evaluación, la evaluación de ese código (es decir, nuestro valor hexadecimal necesario) será el resultado del script. El resultado de este script es lo que vería si el script se ejecuta en ESTK o en Script Bay. Cuando se ejecuta como un mensaje BridgeTalk, BridgeTalk devuelve ese resultado en un objeto Result.
Definimos la función onResult que le dice a nuestro sistema de mensajería BridgeTalk qué hacer con el resultado (en nuestro caso, actualizar el cuadro de diálogo según los nuevos valores hexadecimales). Una vez que definamos esto, onResult se ejecutará automáticamente cuando Photoshop termine de hacer lo suyo y devuelva el resultado. Dado que nuestro script BridgeTalk es bastante simple, esto sucede casi instantáneamente. En guiones más complicados puede haber una pausa significativa antes de obtener el resultado. BridgeTalk funciona de forma asíncrona, por lo que la aplicación del remitente puede seguir haciendo lo suyo...
Simplemente enviamos el objeto BridgeTalk.
El único otro aspecto de BridgeTalk que utilicé aquí fue habilitar el botón según el estado actual de Photoshop. Eso también fue muy simple:

función getPhotoshopActive ( ) { 
 var estado = BridgeTalk. getEstado ( "photoshop" ) ; 
 if ( estado ==  "INACTIVO"  || estado ==  "OCUPADO"  || estado ==  "BOMBEANDO" ) { 
  return  true ; 
 } 
 falso retorno  ; }
La conversión real se realizó mediante algunas funciones bastante simples. La web está literalmente cubierta de funciones de JavaScript para la conversión entre Hex y RGB. Lo bueno de usar ExtendScript para crear secuencias de comandos de aplicaciones CS es que tienes un enorme recurso de código disponible.

Las conversiones que necesitaba para este script fueron las siguientes:

Hexadecimal a RGB
RGB a hexadecimal
RGB al nombre del color
Nombre del color a RGB
Aproximación de RGB a CMYK (que es una función muy simple que utiliza GCR ridículamente potente...)
Literal hexadecimal a valores numéricos hexadecimales (para pasar al colorPicker, que devuelve números y no cadenas)
Numérico hexadecimal a literal hexadecimal (para obtener los valores del colorPicker)
De todas estas funciones, las únicas que no encontré en la web fueron las conversiones de nombres de colores. Para eso simplemente utilicé dos objetos json separados. Uno usó el nombre del color como clave para los valores RGB y el otro usó los valores RGB como clave para los nombres. Esta búsqueda simple es bastante rápida y los valores en el cuadro de diálogo se actualizan instantáneamente.

El área del selector de color en realidad se compone de dos partes separadas. Los controles deslizantes simplemente los tomé casi tal como están de un script de muestra realmente interesante que viene con el kit de herramientas ExtendScript (ColorPicker.jsx). Necesitaba cambiar una serie de aspectos para que funcionara como quería, ¡pero ese guión ya preparado realmente me hizo la vida más fácil!

La otra parte es el selector de color del sistema operativo, que se activa al hacer clic en el botón de muestra de color. Esto se hace simplemente usando la $.colorPicker()función integrada en ExtendScript. ¡Pan comido!:)

El siguiente problema es obtener los valores RGB de InDesign y crear las muestras. Obtener el color actual es fácil:

var fillColor = aplicación. trazoFillProxySettings . color de relleno ;
El problema es que es posible que el color activo no sea RGB. A diferencia de Photoshop, no puedes pedirle a InDesign valores RGB de un color CMYK. La solución es cambiar el color actual a RGB y tomar los valores antes de volver a cambiarlos a CMYK. Hay dos problemas con eso:

Eso agrega un "deshacer" a la pila de deshacer de InDesign.
Cuando cambia CMYK a RGB y viceversa, es casi seguro que los valores cambiarán (¿tal vez 100% garantizados?).
El problema número 2 se puede resolver guardando los valores CMYK antes de cambiar el color a RGB y luego restableciéndolos. Sin embargo, esto sólo hace que el problema n.° 1 sea aún mayor, porque tienes aún más pasos para deshacer. Sin embargo, en CS4 y versiones posteriores, el problema n.º 1 se puede resolver elegantemente utilizando UndoModes. UndoModespermitir que los scripts especifiquen cómo aparecen las acciones del script en la pila de deshacer (similar a la funcionalidad disponible para los complementos). Uno de los modos de deshacer es UndoModes.AUTO_UNDO. Esto adjunta las acciones del script a la acción ejecutada previamente y no aparece en absoluto en la pila de deshacer. ¡Sí! 8)

Crear las muestras es tan simple como:

var addColor = appOrDoc. colores . agregar ( { espacio : ColorSpace. RGB , colorValue : d. rgb } ) ; 
intente { 
 if ( d. colorName . text  ! = "" ) { 
  addColor. nombre  = d. colorNombre . texto ; 
 }  más  { 
  añadidoColor. nombre  = d. texto hexadecimal . texto ; 
 } 
} catch ( err ) { 
 alert ( "Ya hay otra muestra con el mismo nombre..." ) ; 
} 
if ( d. cmykSpace . value ) { //CMYK 
 addColor. espacio  = EspacioColor. CMYK ; 
}  else  if ( d. labSpace . value ) { //LAB 
  addColor. espacio  = Espaciodecolores. LABORATORIO ; 
}
Simplemente creamos la muestra, intentamos ponerle un nombre y luego convertimos el espacio de color si es necesario. Por supuesto, todo esto está envuelto dentro de un UndoModes.ENTIRE_SCRIPTpara que esté todo bonito y ordenado...:)

¡Eso (y aproximadamente un total de 1100 líneas de código, incluido todo el material de la interfaz de usuario) es todo lo que hay que hacer para crear este fantástico script!

Etiquetas: InDesign , Script UI , Scripting , Scripts
Jeff dice:
15/11/2010 a las 16:00
¡Muchas gracias por esto! Acabo de descargarlo y no puedo esperar para usarlo. Hemos estado necesitando colores hexadecimales en Indesign desde hace bastante tiempo, usamos la aplicación para muchas de nuestras necesidades de composición y estructuración de alambres.

¡Salud!

Responder
Susana dice:
26/09/2012 a las 19:03
Me encanta este script y lo uso en CS5. Acabo de recibir CS6. ¿Funcionará en CS6?

Responder
Robbie Kelly dice:
02/05/2011 a las 17:41
Excelente. Justo lo que necesitaba. Muchas gracias.
R

Responder
Brandon dice:
17/02/2012 a las 16:19
¡Este guión es IMPRESIONANTE! ¡muchas gracias! No puedo creer que Adobe haya dejado esta característica fuera de su versión. Parece un gran descuido. Con tu guión, mi proyecto se volvió mucho más fácil. ¡Salud!

Responder
todd dice:
23/08/2012 a las 16:12
bloquea mi versión cs5 de indesign cuando uso el complemento en lugar del script. Además, la nueva muestra hexadecimal no me permite agregar un valor hexadecimal numérico para crear una nueva muestra. Sólo se extraerá del color de primer plano.

Responder
Susana dice:
26/09/2012 a las 19:04
Vaya, publiqué eso en una respuesta. ¿Funcionará este script en CS6?

Responder
Harbs dice:
27/09/2012 a las 3:24
Probablemente, pero no lo he probado. ¿Por qué no lo pruebas y me cuentas? 😉

Responder
Guz dice:
02/10/2012 a las 11:01
Se bloquea mi inDesign CS5.5 cada vez que hago clic en la “nueva muestra hexadecimal”... Lástima, parece una excelente opción para colores hexadecimales.

Responder
Greg dice:
28/10/2012 a las 15:08
No funciona en CS6. Maldito.

Responder
Nancy Wirsig McClure dice:
31/12/2012 a las 12:35
El script funciona muy bien en InDesign CS6. Es fácil de usar (lo cual fue un alivio para mí después de leer el intimidante material "bajo el capó" anterior).

Se instala mediante Extension Manager. Hay instrucciones claras y simples en el archivo Léame dentro del zip (¡mucho mejores que las instrucciones promedio!)

¿Puedo sugerir que se agregue mi párrafo anterior en la parte superior de la publicación, junto al enlace de descarga?

Estoy muy feliz de que esto esté aquí.

Responder
franco dice:
08/10/2013 a las 12:02
Funciona bien en InDesign CC.

Responder
Kevin dice:
05/12/2013 a las 10:09
TÚ GOBIERNAS!!!

Sólo un par de notas para otros diseñadores:

• Las instrucciones están en ZIP. Fácil Peesy.
• Tuve que instalar manualmente en InD CC (Ex Manager no funciona)
• No puedes encontrar la opción en las otras paletas de colores, solo muestras

No puedo entender por qué Adobe no incluiría controles HEX y HSB en InD... Deben ser conscientes de que muchos diseñadores web y móviles están usando esto para guías de diseño y estilo y necesitan esas funciones. ¡¡¡PONLOS YA!!! ¡¡¡ES 2013!!! ¡¡¡YA DEBERÍAMOS TENER COCHES VOLADORES!!! HEX y HSB no es mucho pedir 😉

Responder
Rafael dice:
25/03/2014 a las 10:17
@Kevin

> • Tuve que instalar manualmente en InD CC (Ex Manager no funciona)

Puede convertir MXP a ZXP (el formato de extensión en CC) con el administrador de extensiones CS6. La opción está en Herramientas > Convertir MXP a ZXP.

¿Qué pasa con el administrador de extensión CC, preguntas?… No. Ja, ja, ja… No, en serio, eso es ridículo.

> ¡¡¡ES 2013!!! ¡¡¡YA DEBERÍAMOS TENER COCHES VOLADORES!!!

AHORA ES 2014, ¿DÓNDE ESTÁ MI HOVERBOARD???

Responder
vagabundo dice:
28/05/2014 a las 14:25
¡Gran guión! Me pregunto: ¿tiene o tal vez ha visto en alguna parte un script de complemento que le permite usar un selector de color HSB dentro de InDesign como en PSD y AI?

Si no, ¿te importaría hacer uno?:)

Responder
Una dice:
20/08/2014 a las 11:13
De un científico (es decir, ¡cero conocimiento de todo este tipo de cosas!) que se embarca en un proyecto creativo y aprende sobre la marcha, muchísimas gracias, ¡no solo funcionó de maravilla, sino que un idiota como yo podría seguir tus claras instrucciones! ¡Muy apreciado!

Responder
KimZ dice:
11/12/2014 a las 12:54
Funcionó a las mil maravillas y me ahorró MUCHO tiempo en un proyecto muy apresurado. ¡GRACIAS!

Responder
Tom P dice:
06/01/2015 a las 20:21
No funciona con CS6 (v8.02) en Mac OS 10.9.5 (Mavericks). Recibe un error inmediatamente después de seleccionar "Nueva muestra hexadecimal" en el panel Muestras: "Datos de imagen no válidos".

Se instala por primera vez copiando la carpeta en la carpeta CS6 Scripts. El segundo intento utilizó Extensions Manager CS6. Ambos con el mismo resultado”

InDesign se acaba de iniciar con un único documento nuevo abierto (Archivo > Nuevo > Documento).

¿Alguna sugerencia? ¿Hay alguna información adicional que pueda proporcionar?

Gracias,

Tomás

Responder
David Blatner dice:
03/04/2016 a las 17:40
Increíble… ¡Acabo de probar esto en InDesign CC 2015.3 y funciona! Sé que es mucho menos importante en CC, porque Adobe agregó códigos hexadecimales para los colores RGB, pero me encanta la capacidad de este script para "copiar el color de primer plano de Photoshop".

--------

Líneas numeradas

¿Alguna vez deseaste que InDesign tuviera la capacidad de numerar tus líneas? ¡Pues ahora lo hace con un pequeño guión!

“Number Lines by Style” es un script que le permite agregar números de línea al texto de estilos específicos. Trabajo agregando marcos de texto anclados al comienzo de cada línea. El script numerará las líneas de la página actual únicamente.

“Number Lines by Style” fue escrito en su forma original para Koren Publishers. ¡Les agradecemos su consentimiento para compartirlo!

Descargue el script desde aquí.

Coloque el script en la carpeta de su Panel de scripts
Asegúrate de que la página correcta esté activa
Haga doble clic en el script en el Panel de scripts
Seleccione el estilo o estilos a numerar y haga clic en Aceptar.
Aquí tenemos una lista de compras de las cosas más importantes que podría necesitar. 😉



Queremos numerar los elementos de la lista, así que ejecutamos el script y seleccionamos el estilo de párrafo Líneas numeradas:



Que numera nuestros artículos:



Por supuesto, el ejemplo es un poco tonto, porque podemos usar simplemente números de párrafo. La única situación similar a esta, en la que es posible que desee utilizar este script, es cuando necesita los números fuera del marco de texto.

Un ejemplo más clásico sería una situación en la que necesitarías cada línea numerada y los párrafos tienen más de una línea:



En este caso, ejecutaría el script y seleccionaría todos los estilos utilizados en el ensayo:



¡Presto! líneas numeradas:



El script utiliza un estilo de objeto para los marcos de texto anclados, así como un estilo de párrafo para los números dentro del marco. Puede ajustar estos estilos para modificar la posición y el formato de los números.
¡Divertirse!

Etiquetas: InDesign , Guiones
InDesignSecrets »Archivo del blog» Agregue rápidamente números de línea con este script gratuito dice:
01/03/2010 a las 10:48
[…] puede leer más y descargar el script desde esta página en In-Tools […]

Responder
Harbs dice:
01/03/2010 a las 19:07
Acabamos de cargar la versión 1.0.1 que corrige un par de errores encontrados por Caleb Clauset. (¡Gracias Caleb!)

Responder
perasalvino.es - » Numerar lineas de un estilo dice:
02/03/2010 a las 9:29
[…] El script se puede bajar de la web de in-tools.com. […]

Responder
Pierre Labbé dice:
14/03/2010 a las 13:26
Es muy genial.
¿Puedo hablar de este guión en un blog francés?

Responder
Mohamed Yehia dice:
19/03/2010 a las 15:16
Muy bueno, pero está numerando una línea vacía, no me gusta de esta manera, por otro lado, estoy muy feliz de descargar este script. Espero que mi idea se haga realidad.
Este script debe tener algunas opciones más que nos permitan controlar la forma de numeración y el valor inicial del número.

Responder
Harbs dice:
20/03/2010 a las 17:11
@Pierre: ¡No hay problema!

@Mohamed: ¡Grandes ideas! Intentaremos agregarlos cuando tengamos la oportunidad.

Responder
mitch dice:
19/04/2010 a las 19:35
Gracias por esto. ¿Hay alguna forma de revertirlo? Es decir, necesito números de línea en una versión del documento que irá a un comité para su revisión, pero necesito eliminarlos antes de su publicación.
¡Gracias de antemano!

Responder
Harbs dice:
20/04/2010 a las 1:54
Puedes realizar una búsqueda/reemplazar para eliminar los marcadores de anclaje si no hay otros marcadores en tu historia.

Responder
MG dice:
01/06/2011 a las 18:45
Parece que no puedo eliminar los números más tarde, cuando ya no los necesito. ¿Sugerencias?

Responder
Mike dice:
10/05/2010 a las 10:26
Parece que no puede ver la lista de estilos en CS5: la ventana del script está vacía

Responder
Harbs dice:
10/05/2010 a las 11:39
Mmm.

Aún no lo he probado en CS5. Intentaré comprobarlo...

Responder
Harbs dice:
10/05/2010 a las 15:04
Acabo de probar en CS5 y parece funcionar correctamente.

¿Es posible que la página actual no tenga texto?

Solo muestra estilos de párrafo que aparecen en la página actual.

Responder
diseño web dice:
29/07/2010 a las 8:28
¡Sigue con el buen trabajo! Es muy genial.

Responder
Diseño web Breda dice:
07/08/2010 a las 5:56
Hola Harbs, ¡gracias por este pequeño e ingenioso guión! Tengo InDesign CS5 y no parece funcionar con esta versión. ¿Estoy haciendo algo mal aquí? Algunas de las páginas aún no tienen texto. ¿Podría ser eso?

Responder
Harbs dice:
08/08/2010 a las 3:10 am
¿De qué manera no funciona?

¿Hay algún tipo de error?

Responder
JoeVan dice:
17/08/2010 a las 10:38
¿Existe alguna posibilidad de que tenga la opción de comenzar la numeración en un número en particular? Gracias por el útil guión.

Responder
frasta dice:
28/08/2010 a las 15:37
Los estilos de párrafo utilizados en objetos agrupados (p. ej., figura agrupada con título de figura) no aparecen en la lista de estilos de párrafo. Al menos en CS4. Por lo demás genial, llevo mucho tiempo buscando un guión así.

Responder
Harbs dice:
29/08/2010 a las 1:41 am
@franza: Buen punto sobre los objetos anidados. Los objetos anidados introducen una complejidad considerable, especialmente en lo que respecta a la secuencia numérica. Tendré que pensar en esto…

Responder
KC dice:
28/08/2010 a las 22:06
Acabo de probar esto y es genial. Una cosa es que no puedo hacer que los números pasen a la página siguiente. Creé un estilo solo para números de línea y todavía no funciona. ¿Alguna sugerencia?

Responder
Harbs dice:
29/08/2010 a las 1:41 am
@KC: El script funciona página por página. ¿Qué estás tratando de hacer exactamente?

Responder
Diseño web Utrecht dice:
06/09/2010 a las 17:04
Deberían implementarlo de forma estándar.

Responder
waterontharder dice:
05/10/2010 a las 5:38
¿Existe alguna posibilidad de que tenga la opción de comenzar la numeración en un número en particular? Gracias por el útil guión.

Responder
ejemplo de carta de renuncia dice:
01/11/2010 a las 6:34
Los estilos de párrafo utilizados en objetos agrupados (p. ej., figura agrupada con título de figura) no aparecen en la lista de estilos de párrafo. Al menos en CS4. Por lo demás genial, llevo mucho tiempo buscando un guión así.

Responder
sitio web laten maken dice:
05/11/2010 a las 18:26
¡Debería haberlo sabido hace unos 2 meses! jajaja
¿Esto también funciona en CS5?

Responder
Kantoormeubelen dice:
07/11/2010 a las 5:14
¿No hay noticias de Adobe sobre esta opción de numeración de líneas? ¿No deberían incluirlo en un parche para CS5? Realmente lo creo, porque parece bastante vital y hace que la legibilidad sea mucho más fácil.

Responder
xfbml dice:
16/11/2010 a las 5:28
Gran herramienta. Tuve este problema preciso y esto lo solucionó. No sé por qué InDesign no tiene esta opción en el cuadro de diálogo Propiedades. Gracias

Responder
frasta dice:
03/12/2010 a las 19:00 horas
Me gusta el script, a pesar del “problema” de los objetos anidados, pero ¿podrías hacerlo funcionar para un documento completo de una sola vez y no sólo página por página? Tal como está ahora resulta molesto aplicarlo en libros o incluso en artículos que superen unas pocas páginas.
Muchas gracias
Franz

Responder
Peter en KnowhowPro dice:
09/12/2010 a las 15:44
Si el script pudiera expandirse para aplicar una etiqueta de condición única a los anclajes, los números podrían mostrarse y ocultarse sin tener que eliminar los anclajes. Si la condición única no existe, el script podría pedirle al usuario que continúe sin ella, que la cree para el usuario o que salga y permita que el usuario la cree.

Saludos,

Pedro

Responder
Harbs dice:
09/12/2010 a las 16:25
Hola Pedro,

¡Buena idea!

Responder
Stéphane dice:
12/04/2011 a las 3:28
¿Hay alguna manera de eliminar lo que crea el script sin hacerlo a mano? No hay función de deshacer. (por ejemplo, si cambias de opinión más tarde).
Saludos

Responder
Harbs dice:
30/04/2011 a las 20:13
No. Actualmente no existe ninguna función de deshacer. Aunque es una buena idea…

Responder
Ian dice:
28/04/2011 a las 22:54
El guión es muy útil, pero estoy buscando algo que pueda numerar cada quinta línea y en varias páginas. Mi proyecto es traducir una obra de teatro del francés al inglés. Cada página tiene dos columnas de texto, una en francés y otra en inglés. Ambas columnas enlazan a sus respectivos idiomas en las otras páginas. ¿Hay alguna posibilidad de que se esté trabajando en una herramienta de numeración de varias páginas con un incremento de cinco líneas?

Responder
Harbs dice:
30/04/2011 a las 20:16
No. Eso está más allá del alcance de este sencillo guión.

Sin embargo, no dude en contactarnos para ofrecerle una solución personalizada...:-)

Responder
katherine dice:
27/06/2012 a las 10:34
Querido Harb,

Hola mi nombre es Katherine y estoy trabajando en un proyecto muy similar al de Ian. ¿Pudiste encontrar alguna solución que te permita numerar texto cada 5 líneas? No tengo 2 columnas en la misma página, por lo que lo que más me preocupa es obtener los números de línea cada 5 líneas. ¡Cualquier ayuda sería maravillosa, gracias por tu tiempo!

-Katherine

Responder
Harbs dice:
30/04/2011 a las 20:12
Solo una nota rapida:

Acabamos de subir una versión 1.0.2. Parecía haber un error en una de las últimas actualizaciones de InDesign CS5 (posiblemente 7.0.3 o 7.0.4) que rompía el script.

Hemos solucionado el problema.

Responder
Zalman dice:
28/06/2011 a las 10:19
Me encanta el guión, pero ¿hay alguna forma de seleccionar un estilo de carácter para los números y una forma de seleccionar en qué lado del cuadro de texto debe ir? Estoy trabajando en un documento de derecha a izquierda, pero está poniendo los números en el lado izquierdo.
Además, veo que muchos usuarios solicitan poder seleccionar dónde comienzan los números. ¡Eso sería genial! ¿Qué pasaría si todos los cuadros de texto anclados estuvieran unidos entre sí y tuvieran números fluidos o tal vez un estilo de párrafo numerado donde pueda usar la opción "reiniciar numeración" de iDesigns...

Esto puede ser mucho para un script simple y gratuito, pero si tuviera funciones suficientemente sólidas, estoy seguro de que muchas personas estarían dispuestas a pagar por él como un complemento normal, ¡sé que yo lo haría!

¡Gracias por todas sus excelentes soluciones!

Responder
Harbs dice:
28/06/2011 a las 12:29
Los números y los marcos en los que residen tienen estilos aplicados.

Puede cambiar el estilo y la posición dentro de esos estilos.

Responder
DP dice:
01/11/2011 a las 20:31
Hola,

Para dar seguimiento a lo que KC solicitó el 28/08/2010, a menos que esté usando mal el script, la numeración de líneas se reinicia desde 1 con cada nuevo cuadro de texto, incluso si el cuadro de texto es solo una continuación del contenido del cuadro de texto anterior. .

Tengo un informe que ocupará más de una página, ¿hay alguna manera de que la numeración de líneas sea continua? Por ejemplo, si el último número de línea en la página uno es 50, ¿el siguiente número de línea es 51 (no 1) en la página siguiente?

Gracias.

Responder
Juan Smith dice:
17/08/2012 a las 13:06
¡Aquí igual! La numeración de líneas reinicia cada página incluso si el marco continúa: (

Responder
Terry Spock dice:
13/04/2012 a las 14:41
¡El guión funciona increíble! Debe estar integrado en InDesign con la opción de reiniciar o continuar en cada página.

Responder
Mona Reich dice:
31/05/2012 a las 5:51
¡Gran guión!
Por alguna razón que no puedo entender, ocasionalmente cambia
el salto de línea (aproximadamente el 10% de las páginas en un libro de 350 páginas).
No hay nada especial en los párrafos involucrados en esto, todos tienen el mismo formato...
¿Alguna idea de qué podría ser esto y cómo prevenirlo?

mejor:

Mona Reich

Responder
Jack dice:
16/07/2012 a las 4:51 am
¿Cómo eliminar los números de línea una vez aplicados?

Responder
Harbs dice:
16/07/2012 a las 16:46
Puede eliminar los marcos de texto o los marcadores de anclaje. (Puede utilizar buscar/cambiar para eliminarlos).

Responder
Soumendu dice:
01/08/2012 a las 15:17
Tenemos el siguiente requisito:
1. El script debe numerar solo las líneas de texto y no las tablas/imágenes.
2. Debe insertar los números de línea sin solicitar un mensaje. Básicamente, debemos poder llamar a esto desde InDesign Server CS5. .5. Es eso posible

Gracias
Soumendu

Responder
VeraM dice:
05/09/2012 a las 00:14
Gracias por este maravilloso guión. Le pasaré esto a mis amigos diseñadores. Los clientes también estarán felices de tener los números de referencia. Las revisiones ahora deberían realizarse con mayor fluidez. ¡Sigan con el buen trabajo!

----------

### Jump to page in book... ir a pagina en libro


InDesign tiene un atajo realmente bueno para saltar a una página específica en un documento: Control/Comando J. Antes de CS3 activaba el área de entrada del número de página en la parte inferior de la ventana del documento, pero mucha gente lo pasaba por alto, por lo que Adobe cambió. a un cuadro de diálogo que aparece.

Sin embargo, cuando se trabaja con archivos de libros, este comando resulta un poco corto. Si desea saltar a una página específica que podría estar en un archivo diferente (que tal vez ni siquiera esté abierto), no existe una forma rápida de hacerlo.


Creamos este script para superar esta deficiencia.

Para utilizar el guión:

Descargue el guión aquí .
Coloque el script en la carpeta de su Panel de scripts.
La forma más sencilla de encontrar la carpeta es abriendo el panel de scripts en InDesign (Ventana -> Automatización -> Scripts) y haciendo clic derecho en uno de los elementos del panel. Seleccione abrir en Finder/Explorer.
Ejecute el script.
Para ejecutar un script, simplemente haga doble clic en él en el Panel de scripts. Recomendamos asignar un método abreviado de teclado (tal vez Alt/Opción J) para facilitar la ejecución del script.
Aparecerá este cuadro de diálogo:
saltar_a_página
Escriba el número de página de su libro e InDesign lo llevará a esa página, incluso abriendo el archivo si está cerrado.
Advertencias:

Debes escribir un número , incluso si numeras tus páginas con letras.
Los números deben ser numeración absoluta desde el inicio de su archivo de libro. Por lo tanto, si tiene material frontal y la numeración comienza en varias páginas del libro, debe escribir el número a partir del material frontal, no desde el inicio de la numeración.
Etiquetas: InDesign , Guiones
Eugenio dice:
03/07/2009 a las 7:23
¿Qué pasa si tienes 2 libros abiertos? ¿Asumo que simplemente va al libro que está activo?

Responder
Harbs dice:
03/07/2009 a las 7:58
¡Gran punto!

El comportamiento fue que solo usaba el libro de portada, pero simplemente actualicé el guión. Ahora presentará un cuadro de diálogo que le preguntará qué libro utilizar.

La versión más nueva se encuentra en la misma ubicación de descarga.

Responder
Zev Teich dice:
03/07/2009 a las 11:24
¡He estado esperando esto durante mucho tiempo! ¡Gracias!

Responder
Todd dice:
04/08/2011 a las 12:41
¡¡Este es un concepto realmente genial!! Lo único que me haría usarlo mucho más sería si pudiera ingresar la sección real y el número de página (por ejemplo, 5-3 en lugar de 128 o 12-1 en lugar de 150). ¿Existe una forma posible de escribir un script para que pueda lograr esto?

¡Gracias! ¡¡Continúa con el buen trabajo!!

Responder
miguel dice:
11/07/2012 a las 21:20
Hola Harbs,
pensé que debería compartir mi guión contigo. Es una versión más corta de lo que estás pasando. Hace lo mismo pero permite ingresar prácticamente cualquier tipo de número de página: i, ii, iii, 1, 2, 3 y también números de sección. Mira esto.

Miguel

if(app.books.length>0){
var d = app.dialogs.add({nombre:”Ir a la página n.º del libro”,canCancel:true});
var dCol=d.dialogColumns.add();
dCol.dialogRows.add().staticTexts.add({staticLabel:”Página #:”})
var myBookPg = dCol.textEditboxes.add( {stringList:app.books.everyItem().name, selectedIndex: 0, minWidth: 150});
dCol.dialogRows.add().staticTexts.add({staticLabel:”Libro:”})
var myBookDD =dCol.dropdowns.add( {stringList:app.books.everyItem().name, selectedIndex: 0, minWidth:150 });
resultado var = d.show();
if(resultado==true){
var miLibro=app.books.itemByName(miLibroDD.stringList[miLibroDD.selectedIndex]);
for(a=0; a<myBook.bookContents.length; a++){
var fdoc=app.open(File(myBook.bookContents[a].fullName), false);
if(fdoc.pages.itemByName(myBookPg.editContents).isValid){
fdoc=app.open(File(myBook.bookContents[a].fullName), true);
app.activeWindow.activePage = fdoc.pages.itemByName(myBookPg.editContents);
romper;
}
fdoc.close(GuardarOpciones.NO);
}
d.destroy();
}
}

-------

### Historial de volver atrás (ctrl z)

InDesign ofrece un increíble soporte para deshacer. ¡La cantidad de deshacer disponibles en InDesign es prácticamente ilimitada! Sin embargo, puede resultar muy tedioso deshacerlo varias veces. También es propenso a errores porque puedes deshacer muchas cosas por error si lo haces muchas veces en rápida sucesión.

Si bien existen otros productos que ofrecen múltiples deshacer de diferentes maneras, hemos encontrado que estos sencillos scripts son muy útiles.

-------

### Estructura de estilos  (Show base on)

Si alguna vez recibió un documento complejo de una fuente desconocida, sabrá lo difícil que puede ser descifrar la lógica (o la falta de ella) utilizada para configurar el documento. Cuando se configura correctamente, la estructura de dependencias basadas en estilos es una herramienta tremendamente poderosa para controlar los atributos del texto, pero tratar de descubrir cómo se interrelacionan los estilos puede ser muy difícil.

No hay forma de ver qué estilos se basan en qué otros estilos, aparte de abrir cada estilo y examinar la selección basada en. Este guión fue creado para ayudar a descubrir cómo se relacionan los estilos entre sí.

----

### Variables de texto

Las variables de texto se introdujeron en InDesign CS3. Ofrecen enormes funciones que ahorran tiempo y garantizan la calidad, lo que garantiza que el texto variable siempre tenga el contenido correcto.

Si alguna vez ha necesitado insertar muchas variables, probablemente se haya sentido frustrado porque no existe una forma realmente rápida de hacerlo. Puede asignar un método abreviado de teclado a cada variable individual, pero si tiene una cantidad significativa de variables que utiliza, esta no es una opción realmente viable.

Creamos el script "Insertar variable" para facilitar el proceso de inserción de variables. Para usar el script, simplemente haga doble clic en el script y aparecerá este cuadro de diálogo:

----

### Exportar pdf separados de un libro y otras opciones

Exportar documentos de libros a archivos PDF individuales
En el panel Libro de InDesign, si selecciona Exportar libro a PDF en el menú lateral del panel, InDesign crea un único archivo PDF, ya sea de los documentos seleccionados en el panel o de todos los documentos cuando no hay ningún documento seleccionado. No importa lo que seleccione, el resultado siempre será un único archivo PDF.

El script descrito en esta página permite la exportación a PDF de los capítulos individuales del libro. Ofrece dos modos de exportación más: exportar cada página de los capítulos seleccionados como un archivo PDF separado y exportar los capítulos seleccionados por sección. Al exportar por sección, puede optar por incluir los marcadores de sección o los prefijos de sección en los nombres de los archivos. Los rangos de páginas siempre se incluyen en la exportación de secciones, ya que el mismo marcador/prefijo de sección se puede utilizar en más de una sección.

----------

### Exporte libros y documentos a PDF y recuerde la configuración

Cuando exporta un documento o libro de InDesign a PDF, no recuerda en qué carpeta se guardó, qué nombre se usó para la exportación, qué ajuste preestablecido se usó y que se exportó como un PDF impreso. El resultado es que los archivos PDF a menudo terminan en carpetas donde no deberían estar, con un nombre que realmente deseaba cambiar y, a veces, con un ajuste preestablecido que no deseaba. Si recuerda este comportamiento molesto (o, más bien, la falta de comportamiento), a menudo tendrá que seleccionar todas esas cosas cada vez que exporte el documento o libro.

Por ejemplo, supongamos que exporta el documento uno.indd a la carpeta revistas y luego exporta dos.indd a folletos . Ahora regresa a one.indd , realiza algunos cambios y lo exporta nuevamente; pero la exportación de PDF de InDesign ahora selecciona la carpeta del folleto, no la carpeta de revistas, que usó anteriormente para este documento, por lo que debe seleccionar la carpeta de revista nuevamente. Lo mismo ocurre con el ajuste preestablecido que usaste.

Por lo tanto, la configuración de exportación se recuerda a nivel de la aplicación, mientras que debería recordarse a nivel del documento o libro. El script descrito en esta página soluciona eso.

Usar
El script muestra este cuadro de diálogo:

Exportar PDF

El nombre del libro o documento se muestra en Nombre del PDF: con el tipo de archivo cambiado a .pdf . La ruta del libro o documento se muestra en la carpeta Salida. Aquí puede escribir una carpeta diferente o hacer clic en el icono de la carpeta para seleccionar una carpeta usando el cuadro de diálogo de carpeta del sistema operativo. Esto determina solo la carpeta de salida, no cambia la carpeta del documento o del libro. En Preset: puede seleccionar un preset.

Cuando hace clic en Aceptar para continuar, las selecciones que realizó en el cuadro de diálogo se almacenan en el documento o libro. La próxima vez que ejecute el script en este documento o libro, el script recupera estos datos y los inserta en el cuadro de diálogo.

Libro o documento
Si hay un documento abierto, el script asume que desea exportar ese documento, incluso si hay un libro abierto.

Si hay un libro abierto y no hay documentos, el script supone que desea exportar el libro. Si hay dos o más libros abiertos, el guión le pide que seleccione uno.

Historial de versiones
22 de septiembre de 2012: el script ahora le permite exportar libros y documentos a una carpeta diferente.

11 de diciembre de 2010: Hubo un problema de visualización en el campo de nombre del PDF con nombres de ruta largos y un problema de visualización cuando se presionó Cancelar. Ambos han sido arreglados.

27 de noviembre de 2010: publicado.

---------------
### Show font data

Mostrar las fuentes de un documento con tipo y estado
Desde CC 2014, el cuadro de diálogo Buscar fuente de InDesign ya no muestra el tipo y el estado de las fuentes de un documento. El guión soluciona eso. Ejecute el script con un documento abierto y mostrará el estado y el tipo de fuentes como se muestra en la captura de pantalla.

Mostrar estado y tipo de fuente

Tipo de fuente: puede ser ATC, mapa de bits, CID, OCF, OpenType CCF, OpentType CID, OpenType TT, Truetype, Type 1 o Desconocido. Las fuentes de Adobe tienen (AK) adherido a su tipo.

Estado de la fuente: Falsa, Instalada, No disponible, Sustituida o Desconocida.

Para mostrar más detalles de una fuente, selecciónela y haga clic en Detalles . Esto abre una nueva ventana y simplemente enumera todas las propiedades de fuente expuestas a secuencias de comandos y los tamaños de letra utilizados en el documento.

Mostrar detalles de fuente

Para guardar el contenido del cuadro de diálogo en un archivo, haga clic en Guardar ; el archivo se almacena en su escritorio con el nombre ShowFonts.txt y se abrirá y mostrará inmediatamente.
--------------

### Guardar versiones

Guardar versiones
Autor: Martín Fische r. Traducción del alemán al inglés por Kasyan . La fuente está aquí .

saveVersions.jsx realiza un "Guardar como copia" en segundo plano cada vez que "Guarda" o "Guarda como" de tu documento. Las versiones se guardan en una carpeta llamada "Versiones" justo en la misma carpeta donde reside su archivo original de InDesign. Las versiones están numeradas (se le pedirá el número máximo la primera vez que lo use). Puede restablecer el número máximo con VersionsCounter.jsx .

Debería funcionar con todas las versiones de InDesign desde CS3 y superiores. (Lo probé en CC 2018 en Windows y funcionó para mí).

Debe colocar el script Guardar versiones en la carpeta de scripts de inicio de la carpeta Scripts de InDesign .

VersionsCounter.jsx debe instalarse como un script normal: en la carpeta del Panel de scripts .

Este script de evento hace lo siguiente:

1. La segunda vez que guarde un documento (es decir, antes de que se sobrescriba la primera versión guardada), se le pedirá que ingrese el número máximo de versiones para administrar (el valor predeterminado es 5).



2. Después de confirmar el diálogo (ojo, es persistente y espera un número > 0) se creará una copia de seguridad de la versión anterior en una subcarpeta de la carpeta en la que se encuentra el documento llamada “Versiones” . Esta copia de seguridad se denomina “ [nombre del documento] _1.indd ”.



3. Cada vez que guarde (solo si algo ha cambiado en el documento), el número de versión aumentará hasta alcanzar el número máximo de versión; cuando se alcanza el número máximo de versión, el contador se restablece a 1 y el ciclo de numeración comienza de nuevo (primero se sobrescribe (!) “ [nombre del documento] _1.indd ” , la próxima vez “ [nombre del documento] _2.indd ”.



4. Se conserva el historial de deshacer del documento actual.

El número máximo de versiones que administra saveVersions.jsx se puede cambiar con el script VersionsCounter.jsx . El valor asignado actualmente se muestra en el cuadro de diálogo de entrada de forma predeterminada.

Haga clic aquí para descargar el script saveVersions .

Véase también Guardar con respaldo de Gregor Fellenz (grefel)

----------

### Procesador por lotes
(Ver Tambien archivo doc con las ilustraciones)
El guión fue escrito y probado en InDesign 2021 en Windows 10 y Mac.
Haga clic aquí para descargar la última versión 4.8 que además de JavaScript , también admite AppleScript y Visual Basic Script .



Originalmente, este script se escribió para ampliar aún más la funcionalidad de Action Recorder de Rorohiko : puede grabar una acción, exportarla a un archivo jsx y ejecutarla en varios documentos de InDesign. Desafortunadamente, no se desarrolló más allá de la versión beta y se convirtió en un caso desestimado. En algún momento, me di cuenta de que esto puede ser, en cierto sentido, análogo a las funciones de grabación por lotes y acciones de Photoshop. Pero lo que podemos hacer ahora es utilizar un enfoque similar. De hecho, una acción en Photoshop es una serie de comandos simples pregrabados. Con el procesador por lotes podemos ejecutar una secuencia de scripts sencillos.

Ahora debes estar preguntándome: "Bueno, ¿cómo puedo obtener estos scripts 'simples'?" Aquí hay algunas ideas:

Busque el script que necesita en el foro de scripts de Adobe. Lo más probable es que alguien ya lo haya escrito e incluso puedas elegir entre varias versiones. Si no lo encuentra, o lo que encontró no es exactamente lo que desea, puede publicar una solicitud en el foro y hay muchas posibilidades de que alguien escriba (o ajuste) el script por usted porque los scripts simples son fáciles, y Naturalmente, no lleva mucho tiempo escribirlo.
Puede encontrar muchos scripts en la web. Aquí hay algunos enlaces.
Puedes empezar a aprender a escribir scripts. Aquí hay algunos recursos para principiantes.
Estoy planeando crear una sección en mi sitio con scripts que se puedan usar con el procesador por lotes . Voy a proporcionar comentarios y explicaciones detalladas para que incluso los que no escriben guiones puedan ajustarlos a sus necesidades.
Aquí está la descripción de cómo funciona:
La configuración que seleccione en el cuadro de diálogo se guardará después de hacer clic en el botón Aceptar, por lo que no tendrá que volver a seleccionarla la próxima vez que ejecute el script.

La barra de progreso muestra el nombre del archivo que se está procesando.



Proceso
Puede ejecutar el script en uno de los siguientes:

el documento activo
todos los documentos abiertos
el libro activo
los documentos en la carpeta seleccionada
los documentos en la carpeta seleccionada y sus subcarpetas


Desde la lista desplegable, puede elegir qué tipo de documentos procesar:

Sólo documentos (archivos indd)
Solo plantillas (archivos indt)
Documentos y plantillas (archivos indd e indt)


que correr
Puede seleccionar y ejecutar un solo script.



O un conjunto de scripts ubicados en la misma carpeta. En este caso, te recomiendo agregar números al principio de sus nombres para controlar el orden de ejecución. Así: 01_SomeName.jsx, 02_SomeName.jsx, 03_SomeName.jsx y así sucesivamente





A partir de la versión 4, el procesador por lotes puede ejecutar no sólo scripts escritos en JavaScript , sino también en AppleScript (Mac) y Visual Basic Script (Windows). Esto nos brinda enormes oportunidades: por ejemplo, aunque JavaScript es el lenguaje de programación más popular utilizado para automatizar InDesign, es posible que esté más familiarizado con otros lenguajes alternativos. Además, al utilizar estos lenguajes, puede hacer que InDesign interactúe con otras aplicaciones programables, como Microsoft Excel, Word, Access, Outlook , etc., por ejemplo, exportar cada documento como un archivo PDF de tamaño mínimo, adjuntarlo al correo electrónico y enviar por correo o Outlook , o procesar todos los documentos en la carpeta seleccionada y, opcionalmente, sus subcarpetas, obtener la información sobre los enlaces (nombre, ruta, fecha de modificación, tamaño, etc.) y colocarlos directamente en la base de datos de Access o en la hoja de cálculo de Excel. . ¡Las posibilidades parecen estar limitadas sólo por tu imaginación!

Windows: hay archivos vbs, jsx, js y jsxbin disponibles


Macintosh: archivos scpt, jsx, js y jsxbin disponibles


Carpeta de documentos
El panel de carpeta Documentos se activa solo cuando elige la opción de documentos en la carpeta seleccionada (y sus subcarpetas) para que pueda elegir la carpeta a procesar.

Ajustes
Si la casilla de verificación Crear archivo de registro en el escritorio está activada, se creará un archivo de texto en el escritorio con una lista de todos los documentos procesados ​​y los scripts ejecutados.

Si se producen errores durante la ejecución del procesador por lotes, aparecen al final del registro. Por ejemplo, en la captura de pantalla siguiente, puede ver un mensaje de error para un archivo no válido que InDesign no puede abrir.



Si la casilla de verificación Copia de seguridad de documentos originales de InDesign está activada, se conserva la copia original de cada archivo indd: su nombre comienza con " Backup_ ".

Tenga en cuenta que las copias de seguridad nunca se sobrescriben: se agrega un número incremental después del prefijo " Copia de seguridad ". Además, se omiten los archivos cuyos nombres comienzan con " Copia de seguridad ".



Las copias de seguridad creadas por el script pierden sus fechas de creación y modificación debido a limitaciones de JavaScript.

Si Guardar documentos al cerrar está activado, los documentos se guardarán antes del cierre.

Nota importante : los documentos que ya se hayan abierto antes de ejecutar el script se guardarán y permanecerán abiertos. (Esta característica funciona en todas las versiones a partir de CS5: en versiones anteriores, todos los documentos se cerrarán).

Con la casilla Abrir en modo invisible activada, los documentos abiertos no se muestran en la pantalla, lo que puede disminuir el tiempo de ejecución.

Archivo de argumentos (opcional)
El archivo de argumentos es una forma práctica de enviar algunos parámetros (argumentos) al script.

Usar argumentos : le indica al procesador por lotes que use un archivo de argumentos que es un archivo de texto sin formato creado o editado en una aplicación como Notepad , TextEdit . (No utilice Word ). Cuando esta casilla de verificación está activada, obviamente debes seleccionar un archivo: txt o csv .

El archivo contiene una lista (matriz) de parámetros que se pueden delimitar mediante retorno, avance de línea, coma, punto y coma, pila, etc. Cada elemento es una cadena simple, pero se puede convertir fácilmente mediante un script al tipo de datos necesario.

En pocas palabras, el archivo de argumentos es una especie de archivo preestablecido. Por ejemplo, puede utilizar uno para crear archivos PDF para una imprenta y otro para archivos PDF de "tamaño mínimo" que se enviarán por correo electrónico.

Cuando la casilla de verificación Ignorar comentarios está activada, el script ignora los comentarios en el archivo de argumentos, que son comentarios habituales utilizados en ESTK:

// tu comentario
/* tu comentario */
Con tantos parámetros, es útil comentar cada uno de ellos para evitar confusiones.

Separador : aquí puede elegir uno de los siguientes caracteres prediseñados para separar (delimitar) argumentos:

\\n (avance de línea)
, (coma)
; (Punto y coma)
| (Montón)
Además, puedes escribir lo que quieras como separador: personalizado .



Los argumentos se pasan a través de la variable global g.arguments . Por ejemplo, puedes leer el primer argumento así:

var miPrimerParametro = g.argumentos[0];
Aquí hay información más detallada y ejemplos del uso de esta función.

Notas importantes :

No utilice \\r como separador; utilice \\n en su lugar
En InDesign CS3 y versiones inferiores, la función de argumentos no está disponible
No utilice una variable global llamada ' g ' en sus secuencias de comandos (escrita únicamente en JavaScript ) para ejecutarla desde el procesador por lotes porque se usa para el intercambio de datos entre las secuencias de comandos primarias y secundarias.



Utilice la variable g.doc para enviar el documento actual desde el procesador por lotes a un script secundario. Debes usarlo con la opción de todos los documentos abiertos seleccionada; de lo contrario, no funcionará correctamente. Con todas las demás opciones, también puedes usar app.activeDocument o app.documents[0] .

Puede obtener comentarios de su secuencia de comandos utilizando la función global g.WriteToFile() . Sólo tiene un argumento: la cadena que se escribirá en el archivo de registro del escritorio. A continuación se muestra un ejemplo de cómo utilizarlo.

Cuando los archivos se procesan por lotes, todas las advertencias (por ejemplo, fuentes faltantes, enlaces, etc.) se desactivan.

Al final aparece el informe final que indica el número total de documentos procesados, el tiempo que llevó y, si se producen errores, su número.



Al desarrollar scripts para el procesador por lotes, llegué a la conclusión de que sería mucho mejor crear scripts "universales" que funcionen en ambos:

como scripts independientes regulares que se ejecutan en el documento activo en InDesign o ESTK (es mucho más fácil de depurar)
y como los scripts utilizados con el procesador por lotes
Para ello, desarrollé una plantilla que puede usarse como punto de partida para un nuevo script. Haga clic aquí para obtener más detalles y el enlace de descarga.

Otra nota importante más: solo para versiones muy antiguas (por ejemplo, CS3):
con la versión CS3 de InDesign tenía un problema: a veces un script activaba ESTK y comenzaba a cargar datos (modelo de objetos para CS3), lo que tardaría hasta el fin del universo en completarse. .
Para resolver tal problema:

Iniciar ESTK
Seleccione InDesign como destino en la esquina superior izquierda
Haga clic aquí para descargar la última versión 4.8 del script.

De vez en cuando encuentro errores y los soluciono. Existe una pequeña posibilidad de que corregir un error rompa algo más. Por ejemplo, en tiempos de corona, no puedo ir a mi oficina para probarlo áen Mac. Si esto sucede, puedes descargar versiones anteriores desde aquí .

Y finalmente la nota más importante : ¿por qué AppleScript ya no funciona cuando se ejecuta desde el procesador por lotes?

---------------

### Referencias  cruzadas rápidas (Quic reference)


Referencia rápida es un script creado para simplificar el proceso de creación de referencias cruzadas. Gracias a David Blatner por sus útiles sugerencias cuando estábamos creando este guión. Puede leer más sobre la Referencia rápida sobre InDesign Secrets aquí.

Crear referencias cruzadas en InDesign es un proceso algo doloroso. Necesita encontrar el destino y crear un ancla de destino. Luego deberá seleccionar el texto fuente y crear la nueva referencia cruzada. También puedes usar referencias a texto sin anclajes, pero eso es aún más complicado de crear.

Creamos Referencia rápida para que este proceso sea menos doloroso. Para utilizar la Referencia rápida, simplemente seleccione el texto de origen y la Referencia rápida le dará una lista de destinos potenciales. Simplemente selecciona el correcto y presiona Enter. Referencia rápida hará el resto del trabajo por usted.

Incluimos dos archivos diferentes para descargar: un archivo zip del script y un archivo “mxp” de Extension Manager. Puede utilizar cualquiera de ellos para instalar el script. Descargue uno (o ambos) archivos desde aquí: Archivo Extension Manager o Archivo Zip

----------

### script numerador
Ver detalles en este enlace:
https://www.scriptopedia.org/js-indesign/168-numbering-script.html

----------

### Ajustar precios
ver: https://creativepro.com/files/kahrel/indesign/price_adjuster.html

---------

