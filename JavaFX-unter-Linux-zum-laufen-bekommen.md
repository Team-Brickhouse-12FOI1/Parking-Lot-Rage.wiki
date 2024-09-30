# JavaFX unter Linux zum laufen bekommen

> [!INFO]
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



