<h3 align="center">📥 Instalación del sistema 📥</h3>

---

Atomic-Linux busca ser una distribución en base arch que sea facil de instalar y que no te someta a la terminal desde el primer momento, por lo que utilizamos un instalador visual *-Calamares-* para esa tarea, sigue siendo una versión beta que no se exactamente si funciona 100% (aveces lo hace y aveces no) así que depende mucho de tu equipo, sigo integrando soporte, mejorando los scripts y puliendo la interfaz grafica del instalador, cabe recalcar que debes estar conectado a internet para esto.

Así, que, por ende, por ahora basta con tener en claro los siguientes modulos:

---

<h3 align="center">📁 Modulos 📁</h3>

---

<h3>👋 Welcome/Bienvenida 👋</h3>

Este es el primer modulo, muestra la pantalla de inicio (welcome) y la opción de cambiar el idioma, aquí lo unico que tienes que  hacer es hacer click en la opción idiomas y elegir tu idioma correspondiente.

<h3>🌐 Locale/Localidades 🌐</h3>

En este modulo elijes tu ubicación y zona horaria, al hacer esto la hora se va a sincronizar de forma inmediata (si estás conectado a internet), luego,  puedes continuar con el siguiente modulo.

<h3>⌨️ Keyboard/Teclado ⌨️</h3>

Este modulo es bastante simple, como los anteriores, así que no es dificil de adivinar para que es y como utilizarlo, aquí aparece los diferentes idiomas y formatos de teclado disponibles, solo elije tu idioma, tu formato de teclado y listo, tienes teclado configurado.

<h3>💿 Partitions/Particiones de disco 💿</h3>

Este modulo es un poco mas complejo y lo sigo desarrollando,  pero en como tal, es donde selecionas el disco, el tipo de sistema de ficheros (ext4, BTRFS, ETC, sugiero usar BTRFS porque es para lo que está creada TimeShift y es parte importante de lo que caracteriza al OS, ser relativamente inmutable sin serlo realmente), tambien te deja elejir entre **Borrar Todo el Disco** (si lo vas a usar como OS unico) o **Particionamiento Manual** (si lo vaz a usar en *Dual Boot* con otro OS, ya sea Windows o cualquier otra distro de Linux, incluso Mac, aunque sobre Mac no estoy tan seguro, jejejeje), esta es una parte critica porque si borras todo el disco lo pierdes todo y si lo que buscas es un *Dual Boot* limpio no es buena idea, quí depende de lo que necesites o quieras hacer, solo entra, haz tu configuración y dale a siguiente.

<h3>👥 User/Usuario 👥</h3>

Aquí ya estás en el penultimo paso, es facil lo que tienes qu ehacer aquí, crear el nombre de usuario, crear el nombre de tu host *(tu dispositivo)* y crear tu contraseña de usuario, podiras también crear la contraseña sudo manualmente pero te recomiendo encarecidamente que usus la opción de  "Usar contraseña de usuario como contraseña de administrador/sudo", te ahorra las molestias y el script está bastante pulido, así que no deberia de haber ningun problema.

Y el ultimo mmodulo

<h3>📄 Summary/Resumen 📄</h3>

Este modulo es simple y a la vez critico, es el ultimo paso, la "red de seguridad" el ultimo **"¿Estás seguro de continuar?"** que te va a dar el sistema antes de inicar el proceso de instalación, lo que ejecutara en orden los scripts de instalación y hará los cambios en tu maquina, en esencia, solo te aparece un pequeño y rapido resumen de tus elecciones de configuración para el sistema, por lo cual, si sabes lo que elegiste y estás 100% seguro de iniciar, puedes pulsar instalar, pero si vez que algo está mal, puedes ir atras y arreglarlo.

---

<h3 align="center">Instalación Terminada<h3>

Una vez que la barra de progresollegue al 100% te va a pedir reiniciar, una vez que reinicies y veas que la pantalla está negra, quita el USB y espera a que inicie sistema, si arranca y ves pantalla de login: BIEN, lo lograste, solo introduce tu contraseña y entra al escritorio.

Si NO arranca y te manda a BIOS/UEFI con las palabras "No hay dispositivo de arranque", hay dos opciones, 1- El scriptdde calamares para montar las particiones finales no funcionó y te toca montarlas de forma manual (lo que voy a describir en otra seccion de esta Wiki) o 2-directamente el sistema no se instaló bien o se corrompió algo durante la instalación por algun problema de conección con internet o incompatibilidad.

Si sí arranca pero no inicia regreeter pues... Alt + Crtl + F3 y entras en modo Tty3, desde ahí logueate y ejecuta hyprland manualmente con el siguiente comando.
```bash

start-hyprland

```
Una vez dentro de Hyprland, puedes buscar en los logs de booteo con el siguiente comando.
```bash

journalctl -b

```
Y ver que exactamente falló, no daré mas detalles ya que eso va en otra sección así que así se queda, jijijijiji