# Implementierung

## IFTTT - Webhook schreibt Nachricht in Slack Channel

Ein Webhook, der durch einen NFC Tag ausgelöst wird, schreib eine Nachricht "Date_Time #Kaffee" in den Slack Channel "Hackathon".

## Zapier - Slack --> Zoom

Die durch den Webhook erzeugte Nachricht wird von Zapier gecatched. Zapier erstellt nun ein Zoom Meeting für den Zeitpunkt an dem die Nachricht durch den Webhook getriggert wird.

##  Zapier - Zoom --> Slack
Zapier erkennt, dass ein Zoom Meeting erstellt wurde und postet den Zoom Link mit der Nachricht : "Hey, hat jemand Lust auf Kaffee?" in den Slack Channel #kaffeepause.

## Zapier - Slack ---> Phillips Hue
Zapier erkennt eine neue Nachricht im Slack Channel #kaffeeepause getriggert. Die Philips Hue Lampe am Arbeitsplatz ändert die Lichtszene.




