# Markdown-kieli
Markdown-kielen avulla voidaan luoda dokumentteja, jotka sisältävät tekstiä, kuvia ja hyperlinkkejä. Muotoilu perustuu yksinkertaisiin muotoilumerkkeihin eli tageihin. Kielen avulla tehtyjä dokumentteja voi upottaa **web-sivuille**. Myös suosittu ilmainen muistiinpanosovellus **Obsidian** perustuu Markdown- kieleen. 

![chrome_2agSMEzIXW](https://github.com/user-attachments/assets/61072057-5b6b-4da4-a099-a353eed62fc0)

_Obsidian perustuu myös Markdown-kieleen._

##Obsidianin lataaminen
Obsidian on ilmainen kotikäyttäjille ja voittoa tavoitelemattomien organisaatioiden jäsenille.
Sen voi ladata https://obsidian.md/ 

# Powershell-oikeudet
Jotta voit käyttää Visualstudio Codessa virtuaaliympäristöjä tarvitset oikeudet **Powershell**-skriptien suorittamiseen. Se tehdään Powershell-ikkunassa komennolla: `Set-ExecutionPolicy - ExecutionPolicy RemoteSigned`.

## Koodilohkot
Koodilohkolle ei ole valmista painiketta. Koodilohko alkaa kolmella _backtick_-merkillä ja päättyy kolmeen _backtick_ merkkiin. Alkumerkkien perään voi kirjoittaa ohjelmointikielen nimen:

´´´python
print('Hippopotamus')
´´´
| Sarakeotsikko 1 | Sarakeotsikko 2 |
|---|---|
Arvo 1 | Arvo 2
Arvo A | Arvo B

# HTML-tagit
Markdown joukkoon voi myös kirjoittaa **HTML (Hyper Text Markup Language)** Githubissa normaalit Markdown-kielen ylä- ja alaindeksit eivät toimi, vaan ne pitää korvata HTML-tageilla, esim:

Huoneen pinta-ala on 25 m<sup>2</sup>

H<sub>2</sub>0 on veden kemiallinen kaava.

> :bulb: Kätevä tapa tuottaa koodia on varastaa se kaverilta tai pistää Github Copilot varastamaan se. Näin saa tehdä!