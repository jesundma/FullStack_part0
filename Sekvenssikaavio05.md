# Uuden muistiinpanon luominen SPA-sovelluksessa

Kaavio kuvaa tilannetta, jossa käyttäjä kirjoittaa uuden muistiinpanon sivulla https://studies.cs.helsinki.fi/exampleapp/spa ja painaa Tallenna-painiketta.

```mermaid
sequenceDiagram
    participant selain
    participant palvelin

    Note right of selain: Käyttäjä kirjoittaa muistiinpanon ja painaa Tallenna-painiketta
    Note right of selain: JavaScript estää lomakkeen tavallisen lähetyksen
    Note right of selain: JavaScript lisää uuden muistiinpanon näkymään ilman sivun uudelleenlatausta

    selain->>palvelin: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa (JSON-tiedot)
    activate palvelin
    Note right of palvelin: Palvelin tallentaa uuden muistiinpanon
    palvelin-->>selain: HTTP 201 Created (muistiinpano luotu)
    deactivate palvelin

    Note right of selain: Selain pysyy samalla sivulla eikä lataa sitä uudelleen
```

## Tapahtumien kulku

1. Käyttäjä kirjoittaa muistiinpanon ja painaa Tallenna-painiketta.
2. JavaScript käsittelee lomakkeen lähetyksen ja estää tavallisen sivun uudelleenlatauksen.
3. JavaScript lisää muistiinpanon sivulla näkyvään luetteloon.
4. Selain lähettää muistiinpanon palvelimelle JSON-muodossa POST-pyynnöllä.
5. Palvelin tallentaa muistiinpanon ja vastaa tilakoodilla HTTP 201 Created.
6. Selain pysyy samalla sivulla. HTML-sivua, tyylitiedostoa tai JavaScript-tiedostoa ei haeta uudelleen.

**Ero perinteiseen `/notes`-versioon:** SPA-versiossa muistiinpano lisätään näkyviin JavaScriptillä ilman uudelleenohjausta tai koko sivun lataamista uudelleen.

Mermaid-komennot, HTTP-menetelmät, tilakoodit ja verkko-osoitteet on säilytetty teknisesti oikeassa muodossa.
