# Python-asennusongelman korjaaminen
Pythonin ja siihen liittyvän virtuaaliympäristön voi saada toimimaan seuraavilla ohjeilla:

## Pythonin käynnistäminen
Windows sovelluskaupan virhe voi aiheuttaa sen, että Python-tulkin käynnistys ei onnistu. Virhe on tullut Windows 10 päivityksen myötä, eikä siitä ole vielä mainintaa Pythonin asennussivuilla. Virheen voi korjata seuraavasti:

![Sovelluslinkit](https://github.com/MikaVainio/PythonYmparisto/blob/main/AppExecAlias.PNG)

Pythonia koskevat asetukset otetaan pois käytöstä.


***
## Virtuaaliympäristön luominen

Myös virtuaaliympäristön käyttöönottoa koskevassa ohjeessa on virhe. Komennossa käytetään kenoviivoja `\`, eikä kauttaviiva `/`. Myöskään pääversiota ei enää esiinny komennossa. Esimerkki virtuaaliympäristön luomisesta `test`-kansioon on alla.

`C:\Users\mika.vainio.adm>python -m venv C:\test\venv`

Komento luo kansioon `venv`-kansion. Sen sisältä löytyy joukko kansioita. Virtuaaliympäristö otetaan käyttöön `scripts`-kansiosta löytyvällä komentojonolla `activate.bat` komentotulkista `cmd.exe` tai Powershell-skriptillä `Activate.ps1`, jos käytetään PowerShell-terminaalia.

Testasin tämän toiminnan marraskuussa tehdyllä virtuaalikoneella ja se näyttäisi toimivan hyvin. Virtuaalikoneessa on tosin hieman vanhempi Python-versio (3.8) joka on ns. LTR-versio.

_Kiitos Patrickille stackowerflow-linkistä_.





