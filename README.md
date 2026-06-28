# Monitor de clientes para router FiberHome
*Extensión para Gnome 50*
Descomprimir y mover carpeta a ~/.local/share/gnome-shell/extensions/.

*PD. Creado específicamente para el modelo HG5853SF, no fué testeado en otros dispositivos.*

Considerar que el router al momento de ingresar al sitio web, genera una ID única, este, si se llegase a repetir, bota las sesiones actuales, se refresca cada 60 segundos. Si quieres hacer cambios en el router, te recomiendo primero desactivar la extensión.

la ip a la que apunta es 192.168.1.1, puedes cambiarla en *scraper.js*

> await page.goto('http://192.168.1.1/', { waitUntil: 'networkidle2', timeout: 10000 });


Está creado con puppeteer para la recolección de datos. Este crea una sesión en segundo plano y recupera la data realizando los pasos que tu realizarías manualmente desde el sitio web.

*PD2. me da flojera seguir desarrollando la app y añadir un espacio de cambio de ip o más opciones en el menú de configuración de la extensión, ahí sólo podrás cambiar las credenciales, los demás cambios que quieras hcer, tendrás que hacerlo a lo bruto xd*

Creado con 💙 por edeauv
