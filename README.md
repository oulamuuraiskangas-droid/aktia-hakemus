# Hakemus, joka lukee osavuosikatsauksen

- `index.html` on sivu, `data.json` sen luvut ja `putki.py` päivitys.
- `.github/workflows/paivita.yml` ajaa putken arkisin. Jos uutta raporttia ei ole, mitään ei tapahdu.

## Käyttöönotto
1. Luo julkinen GitHub-repo ja lisää nämä tiedostot, myös `.github`-kansio.
2. Settings > Secrets and variables > Actions: lisää salaisuus `ANTHROPIC_API_KEY`. Älä laita avainta tiedostoihin.
3. Settings > Pages: Deploy from a branch, `main`, kansio `/ (root)`.
4. Actions > Päivitä katsaus > Run workflow, ja valitse `force`. Vertaa päivittyneitä lukuja raporttiin.
