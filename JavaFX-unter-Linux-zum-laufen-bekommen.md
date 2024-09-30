# JavaFX unter Linux zum laufen bekommen

> Um JavaFX benutzen zu können wirst du [jdk11-openjdk](https://archlinux.org/packages/extra/x86_64/jdk11-openjdk/) brauchen, da JavaFX einige Bilbliotheken braucht die ab > jdk11-openjdk nicht mehr in der JDK beinhaltet sind.

## Die Java SDK installieren
Zuerst installieren wir die Java SDK.
`pacman -Sy jdk11-openjdk`
...als nächstes brauchen wir noch den helfer-script **archlinux-java** falls es nicht bereits mit der JDK geliefert wurde.
Ob wir den script haben können wir testen mit:
`archlinux-java get`
...wenn der Output wie folgt aussieht dann können wir diesen Schritt überspringen.
`jdk11-openjdk`
Für den Fall das es keinen Output gibt können wir es wie folgt installieren:
`pacman -Sy archlinux-java`

## Die JAVA PATH Variable anpassen
In deiner Home Folder sollte eine Datei sein welche `.bashrc` heißt, falls sie noch nicht existiert dann musst du sie erst ein mal erstellen.
Der Inhalt der Datei sollten dann wie folgt lauten:
```
JAVA_HOME=/usr/lib/jvm/default
export PATH=$PATH:$JAVA_HOME/bin
```
...zudem ist es wichtig, sofern du noch andere Versionen von Java installiert hast, jdk11-openjdk als Standard Environment zu setzen. Das können wir mit dem helfer-script:
`archlinux-java set jdk11-openjdk` 

Damit wird jede shell die wir öffnen wissen wo JAVA zu finden ist.
Um zu schauen ob es bis jetzt geklappt hat kannst du in einer belibigen shell/Konsole `Java` eingeben und schauen ob du eine Antwort bekommst.
 
## JavaFX installieren


