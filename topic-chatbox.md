## Chatbox
Als mijn feature voor de team app heb ik gekozen om een chatbox tussen de gebruiker en het asiel van de honden te bouwen. Voor deze feature ga ik gebruik maken van een live message application. De bedoel is dat wanneer er een chat wordt gestuurd, de 2de partij deze meteen kan zien. Dit bericht wordt meteen opgeslagen in de database en wanneer de chat opnieuw wordt opgehaald komen alle oude berichten weer tevoorschijn.

![chatvoorbeeld](https://camo.githubusercontent.com/37463f32c4d058653c948176175d4cebfc7bccce35a717582d8b3ea7de2e476c/68747470733a2f2f692e696d6775722e636f6d2f6e6b77426b4e752e706e67)

### socket.io vs WebSocket
Socket.io en WebSocket zijn beide erg populaire keuzes. Een paar verschillen tussen WebSocket en socket.io zijn
* WebSocket zorgt voor een TCP (Transmission Control Protocol) connectie, terwijl socket.io een library is om de WebSocket connectie vanaf te halen
* WebSocket heeft geen fallback, terwijl socket.io dit wel heeft.
* WebSocket is een technology, terwijl socket.io een library is voor WebSocket.


Hier een overzichtelijke vergelijking tussen Socket.io en Websocket:

|  | Socket.io  | WebSocket |
| ------------- | ------------- | ------------- |
| Communicatie | Full duplex communicatie met TCP connectie  | Event based communicatie tussen browser en server |
| Proxy en load balancer | ✅  | ❌ |
| Supports broadcasting | ✅  | ❌ |
| Supports fallback opties | ✅  | ❌ |

## Socket.io
Na het researchen heb ik er voor gekozen om te gaan werken met socket.io. Omdat ik best nieuw ben met chatboxen maken en backend op zichzelf vind ik een chatbox zelf maken al een hele uitdaging. Na het researchen bleek ik meer te kunnen vinden over hoe ik met Socket.io een chatbox kan maken en lijkt mij het dus ook een stuk fijner om deze te gebruiken.

## Bronnenlijst
Pedamkar, P. (2021, 19 maart). WebSocket vs Socket.io. EDUCBA. https://www.educba.com/websocket-vs-socket-io/