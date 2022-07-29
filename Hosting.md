# Nicht selber-gehosted

Das Overlay kann auch ohne einen Server genutzt werden, dann funktionieren aber nur statische Elemente.  
Dafür hosten wir dieses Overlay in GitHub-Pages und es kann einfach unter der Adresse <https://cuzimbisonratte.github.io/stream-overlay/overlays/> gefunden werden.
<br><br>
Die spezifischen Adressen sind:
```
Stream startet: https://cuzimbisonratte.github.io/stream-overlay/overlays/start/

Streampause Overlay: https://cuzimbisonratte.github.io/stream-overlay/overlays/pause/

Gaming Overlay: https://cuzimbisonratte.github.io/stream-overlay/overlays/gaming/

Just Chatting Overlay: https://cuzimbisonratte.github.io/stream-overlay/overlays/justchat/

Testbild: https://cuzimbisonratte.github.io/stream-overlay/overlays/testimage/

Stream endet: https://cuzimbisonratte.github.io/stream-overlay/overlays/end/
```
# Selber gehosted
Zum selber hosten wird folgendes benötigt:
- Webserver (Apache, etc.)
- Datenbankserver (MariaDB)

Auf den Webserver müssen einfach alle Dateien aus dem genutzten Release.  
Die Datenbank kann schnell mit folgender SQL-Datei eingerichtet werden:
```sql
CREATE TABLE `stream_overlay` (
  `action_id` int(11) NOT NULL AUTO_INCREMENT,
  `action` varchar(255) NOT NULL,
  `command_issued` timestamp NOT NULL DEFAULT current_timestamp(),
  `bar_text` varchar(255) DEFAULT NULL,
  `other` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`action_id`)
) ENGINE=InnoDB AUTO_INCREMENT=898 DEFAULT CHARSET=utf8mb4;
```
Danach müssen in diesen Dateien die Datenbank-Zugangsdaten eingetragen werden:
- /mobile_controller/send.php
- /mixup/pull.php

Ausserdem kann der Twitch nutzername in `/interactives/other/bottom_bar/script.js` geändert werden.