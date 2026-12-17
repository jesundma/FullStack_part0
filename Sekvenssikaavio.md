# Uuden muistiinpanon luominen

Kaavio kuvaa uuden muistiinpanon tallentamista sivulla https://studies.cs.helsinki.fi/exampleapp/notes.

```mermaid
sequenceDiagram
    participant selain
    participant palvelin

    Note right of selain: Käyttäjä kirjoittaa muistiinpanon ja painaa Tallenna-painiketta

    selain->>palvelin: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    activate palvelin
    Note right of palvelin: Palvelin tallentaa uuden muistiinpanon
    palvelin-->>selain: HTTP 302 (uudelleenohjaus osoitteeseen /exampleapp/notes)
    deactivate palvelin

    Note right of selain: Selain seuraa uudelleenohjausta

    selain->>palvelin: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate palvelin
    palvelin-->>selain: HTML-dokumentti
    deactivate palvelin

    selain->>palvelin: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate palvelin
    palvelin-->>selain: CSS-tyylitiedosto
    deactivate palvelin

    selain->>palvelin: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate palvelin
    palvelin-->>selain: JavaScript-tiedosto
    deactivate palvelin

    Note right of selain: Selain suorittaa JavaScript-koodin ja hakee muistiinpanot

    selain->>palvelin: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate palvelin
    palvelin-->>selain: JSON-tiedot, joissa on mukana uusi muistiinpano
    deactivate palvelin

    Note right of selain: Selain näyttää muistiinpanot, myös juuri tallennetun
```

## Tapahtumien kulku

1. Käyttäjä kirjoittaa muistiinpanon ja painaa Tallenna-painiketta.
2. Selain lähettää muistiinpanon tekstin palvelimelle POST-pyynnöllä.
3. Palvelin tallentaa muistiinpanon ja palauttaa uudelleenohjauksen (HTTP 302).
4. Selain lataa muistiinpanosivun uudelleen.
5. Selain hakee CSS-tyylitiedoston ja JavaScript-tiedoston.
6. JavaScript hakee päivitetyt muistiinpanot palvelimelta.
7. Selain näyttää muistiinpanoluettelon, jossa uusi muistiinpano on mukana.

Kaavio koskee perinteistä `/notes`-versiota, ei `/spa`-versiota. Mermaid-syntaksin komennot sekä HTTP-menetelmät ja verkko-osoitteet on säilytetty alkuperäisessä muodossaan, jotta kaavio toimii oikein.
