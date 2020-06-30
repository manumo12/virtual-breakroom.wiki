# Implementierung

## IFTTT - Webhook schreibt Nachricht in Slack Channel
https://maker.ifttt.com/trigger/Create_Meeting/with/key/kbUGrWdIogcA8OvdikuMdVGqudW0xm9V4z77MFHO9T

Ein Webhook, der durch einen NFC Tag ausgelöst wird, schreib eine Nachricht "Date_Time #Kaffee" in den Slack Channel "Hackathon".

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/IFTTT.PNG)

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Slack%201.png)

***

## Zapier - Slack --> Zoom
-https://zapier.com/shared/9c639fc4993cb4a10b20464ded8b2ccbd5ca84e0
Die durch den Webhook erzeugte Nachricht wird von Zapier gecatched. Zapier erstellt nun ein Zoom Meeting für den Zeitpunkt an dem die Nachricht durch den Webhook getriggert wird.

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%201.PNG)

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%201-1.PNG)

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zoom1.PNG)

***

##  Zapier - Zoom --> Slack
Zapier erkennt, dass ein Zoom Meeting erstellt wurde und postet den Zoom Link mit der Nachricht : "Hey, hat jemand Lust auf Kaffee?" in den Slack Channel #kaffeepause.
-https://zapier.com/shared/ca43e40ddd5e9cbccd7e579b18de2083a8651956
![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%202-1.PNG)

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%202%20-%202.PNG)

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Slack%202.PNG)

***

## Zapier - Slack ---> Phillips Hue
Zapier erkennt eine neue Nachricht im Slack Channel #kaffeeepause getriggert. Die Philips Hue Lampe am Arbeitsplatz ändert die Lichtszene.

![](https://github.com/manumo12/virtual-breakroom/blob/master/Screenshots/Zapier%203%20-%201.PNG)



