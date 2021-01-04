Hier sind alle Commands und was sie machen aufgelistet.

Mit `!help <command>` wird die Syntax für den entsprechenden Command ausgegeben.

# !autochannel
Dieser Command benötigt das Level Admin.
Damit kann das Autochannel-System eingestellt werden.
Dazu muss auf dem Server eine Kategorie vorhanden sein und ein Voicechannel darin, in welchen man joint um einen Autochannel zu erstellen.
Wenn in den Einstellungen der Developer Mode aktiv ist kann man auf die Kategorie und den Joinchannel per Rechtsklick die Id erhalten
um diese im Command zu nutzen.
Das Autochannel-System erstellt wenn jemand in den Joinchannel joint, erstellt daraufhin einen neuen Voicechannel in der Kategorie, welcher
die Berechtigungen der Kategorie verwendet und moved den User in seinen neuen Channel.
Wenn kein User mehr in diesem Voicechannel ist wird der Voicechannel gelöscht.

# !autoroles
Dieser Command benötigt das Level Admin.
Damit kann das Autoroles-System eingestellt werden.
D.h. sobald jemand auf den Server joint bekommt er alle konfigurierten Autoroles.

# !banguild
Dieser Command benötigt das Level BotOwner.
Damit kann ein Discord Server gebannt werden.
D.h. dieser Discord Server wird verlassen und jedes Mal wenn der Bot wieder hinzugefügt wird, wird der Bot diesen Server jedes Mal verlassen.

# !bannedguilds
Dieser Command benötigt das Level BotOwner.
Dieser Command listet die Ids der gebannten Discord Server auf.

# !channel
Dieser Command benötigt das Level Admin.
Damit können Nachrichtenchannel eingestellt werden.
Zurzeit verfügbar sind `welcome` und `leave`.
### welcome
Der `welcome` Channel ist der Channel in dem eine Nachricht gesendet wird, wenn jemand dem Server beitritt.
### leave
Der `welcome` Channel ist der Channel in dem eine Nachricht gesendet wird, wenn jemand dem Server beitritt.

# !clear
Dieser Command benötigt das Level Admin.
Damit werden jede Menge Nachrichten in einem Channel gelöscht. Die Anzahl muss zwischen 0 und 100 sein.

# !deletecategory
Dieser Command benötigt das Level Admin.
Mit diesem Command kann man eine Kategorie und alle Channel darin löschen.
Das ist nützlich damit die Channel nicht einfach aus der Kategorie fliegen wenn die Kategorie normal gelöscht wird.
Um die Kategorie-Id zu bekommen muss in den Discord Einstellungen der Developer Mode aktiviert sein.

# !embed
Dieser Command benötigt das Level Admin.
Mit diesem Command kann man den Bot eine Embed Nachricht schreiben lassen.
Der Command benötigt einen JSON Input wie er [hier](https://leovoel.github.io/embed-visualizer/) erstellt werden kann.

# !help
Dieser Command benötigt das Level Default.
Damit wird die Command Hilfe aufgerufen.

# !invite
Dieser Command benötigt das Level Default.
Dieser Command gibt den Einladelink für den Discord Bot aus.

# !levelroles
Dieser Command benötigt das Level Admin.
Mit diesem Command lässt sich das Levelroles-System einstellen.
Das Levelroles-System gibt einem User die entsprechende Rolle wenn er das benötigte Level dazu erreicht hat.

# !listguilds
Dieser Command benötigt das Level BotOwner.
Dieser Command listet Serverdetails auf auf denen der Bot ist.
Zu den Serverdetails gehören:
- Server ID
- Owner ID
- Owner Name und Discriminator
- Anzahl der User auf dem Server

# !quitguild
Dieser Command benötigt das Level BotOwner.
Mit diesem Command kann der Bot einen Discord Server verlassen.

# !rank
Dieser Command benötigt das Level Default.
Damit wird ausgegeben welches Level man besitzt und wie viele XP man hat. Zudem wird noch ein Ranking ausgegeben.

# !roleprefix
Dieser Command benötigt das Level Admin.
Damit lässt sich das Roleprefix-System einstellen.
Das Roleprefix-System benennt die User um indem es ein eingestellten Prefix vor dem Namen hinzufügt.
Der Prefix wird gewählt nach der höchsten Rolle die einen Prefix besitzt.

# !rr
Dieser Command benötigt das Level Admin.
Damit lässt dich das Reactionroles-System einstellen.
Dieser Befehl benötigt ein custom Server Emote für die Reactionroles.
Die IDs kann man per Rechtsklick kopieren wenn der Developer Mode in Discord aktiviert ist.

# !say
Dieser Command benötigt das Level Admin.
Dieser Command lässt den Bot eine Nachricht schreiben.

# !serverstats
Dieser Command benötigt das Level Admin.
Mit diesem Command lassen sich die Channel für das Serverstats-System einstellen.
Zurzeit gibt es als Serverstats `members` und `bots`.
### members
Zeigt die Anzahl der User auf dem Discord Server an.
### bots
Zeigt die Anzahl der Bots auf dem Discord Server an.

# !support
Dieser Command benötigt das Level Default.
Mit diesem Command wird man zum [Support Discord Server](https://discord.gg/aZKuas4) eingeladen.

# !tictactoe
Dieser Command benötigt das Level Default.
Mit diesem Command kann man TicTacToe gegen andere User spielen oder bald auch gegen eine KI.

# !updateroleprefixes
Dieser Command benötigt das Level Admin.
Mit diesem Command werden einmal alle Roleprefixes auf dem Discord Server geupdated.
Dieser Command lässt sich nur alle 24 Stunden nutzen.

# !warn
Dieser Command benötigt das Level Moderator.
Mit diesem Command kann man einen User warnen.
Der 3. Warn ist ein automatischer Ban.
Die Warns laufen nach einer eingestellten Zeit ab.

# !warns
Dieser Command benötigt das Level Default.
Mit diesem Command wird einem User angezeigt wie viele Warns er hat, von wem, seit wann und bis wann.
Mit dem Level Moderator kann auch ein anderer User angegeben werden.

# !warntime
Dieser Command benötigt das Level Admin.
Mit diesem Command lässt sich einstellen wie lange ein Warn gültig sein soll.

# !xp
Dieser Command benötigt das Level Admin.
Mit diesem Command kann man Usern XP geben, nehmen oder setzen.
Mit `!xp export` bekommt man eine gz oder xz komprimierte csv Datei.
In dieser Datei sind die XP und Level zu den entsprechenden Usern gespeichert.
Im Zweifel kann die gz oder xz Datei mit WinRAR entpackt werden.
Wenn diese Datei das 8 MB Limit überschreiten sollte, sollte man sich im [Support Discord](https://discord.gg/aZKuas4) melden um über einen anderen Weg diese Datei zu bekommen.
