# Toimialueen ryhmäkäytäntö (Default Domain Policy)

Toimialauetta koskevaan ryhmäkäytäntöön tehtiin seuraavat muutokset:

* Tili lukittuu kolmesta virheellisestä salasanasta
* Ainoastaan järjestelmänvalvoja voi avata lukituksen
* Virheellisten salasanojen laskuri nollataan 24 tunnissa
* Pakotettu uloskirjaus sallittujen kirjautumisaikojen ulkopuolella

## Skripti ryhmäkäytöntöjen dokumentointiin

Ryhmäkäytännöt voi dokumentoida skriptin `GPORaportti.ps1` avulla.

```Powershell
# Skripti, joka tuottaa HTML-pohjaisen raportin ryhmäkäytännöistä

# Kysytään käyttäjältä tiedoston nimi ja polku
$Tiedosto = Read-Host -Prompt " Anna tiedoston polku ja nimi"

# Luodaan kaikki GPO:t sisältävä HTML-raportti ja tallentaan se
Get-GPOReport -All -ReportType Html -Path $Tiedosto
```
