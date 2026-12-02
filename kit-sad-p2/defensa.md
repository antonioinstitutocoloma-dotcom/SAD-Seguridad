# Defensa · Variante 4
## Paso 1 · La avería
- Pruebas que se pusieron en rojo:
Me salio mal el A2 y el A7
- Qué miré para encontrarla (orden y lo que vi):
Mire el nftables
- Qué estaba mal y por qué rompía esas pruebas:
Habia una regla que prhohibia el paso de lan a wan en el A1, por lo que estaba antes que las demas reglas y era mas restrictiva.
- Cómo lo arreglé:
lo arregle borrando la regla.
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):
ifname $VPN oifname $DMZ ip saddr $ENOLOGA tcp dport 443 accept
- En qué tabla y cadena, y por qué ahí:
No entiendo lo que me preguntas
- Lo que sale en la comprobación:
Al hacer esto:
./lab.sh enologa
root@enologa:/# curl -s --max-time 3 http://172.16.20.10:443
Me sale esto:
Tienda online de Bodegas Atlantico · producto
- Pruebas del comprobador que cambian, y por qué:
