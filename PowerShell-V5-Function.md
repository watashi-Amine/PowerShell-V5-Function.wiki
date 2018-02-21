# PowerShell-V5-Function
je partage ces fonctions utiles car j'ai passé un  certain temps à les trouver.
> I share these useful features because I spent some time finding them

***
## Afficher-Notification-Windows.ps1
Tout est dans le nom :: cette fonction affiche une notilication windows (tester sous windows 10-server 2016 -server 2012 R2).
> This function displays a windows notification (test under windows 10-server 2016 -server 2012 R2).

Résultat:   >Afficher-Notification-Windows -Titre "une notification" -Message "une notification"
> Result:   >Afficher-Notification-Windows -Titre "une notification" -Message "une notification"

                       ![](https://image.ibb.co/cmxrHc/notif.png)

***
## Envoyer_mail.ps1
Pour cette fonction une configuration supplémentaire est nécessaire.Il faut permettre à **gmail** ou **outlook** ou **votre serveur mail** d'accepter une demande d'une application externe.
> For this function an additional configuration is necessary. **gmail** **outlook** or ** your mail server ** must be allowed to accept a request from an external application.

Résultat :>envoyer_mail -adresse_email ****@gmail.com  -mot_de_passe ****-serveur_smtp smtp.gmail.com -envoyer_mail TEST -text_mail envoyer_mail 
> Result :>envoyer_mail -adresse_email ****@gmail.com  -mot_de_passe ****-serveur_smtp smtp.gmail.com -envoyer_mail TEST -text_mail envoyer_mail 

                        ![](https://image.ibb.co/cz92qx/notif.png)