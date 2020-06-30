# Implementierung

## IFTTT - Webhook schreibt Nachricht in Slack Channel
-Link kann nicht geteilt werden
Ein Webhook, der durch einen NFC Tag ausgelöst wird, schreib eine Nachricht "Date_Time #Kaffee" in den Slack Channel "Hackathon".
![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/IFTTT.PNG)

## Zapier - Slack --> Zoom

Die durch den Webhook erzeugte Nachricht wird von Zapier gecatched. Zapier erstellt nun ein Zoom Meeting für den Zeitpunkt an dem die Nachricht durch den Webhook getriggert wird.

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%201.PNG)

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%201-1.PNG)

##  Zapier - Zoom --> Slack
Zapier erkennt, dass ein Zoom Meeting erstellt wurde und postet den Zoom Link mit der Nachricht : "Hey, hat jemand Lust auf Kaffee?" in den Slack Channel #kaffeepause.

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%202-1.PNG)

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%202%20-%202.PNG)

## Zapier - Slack ---> Phillips Hue
Zapier erkennt eine neue Nachricht im Slack Channel #kaffeeepause getriggert. Die Philips Hue Lampe am Arbeitsplatz ändert die Lichtszene.

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%203%20-%201.PNG)



