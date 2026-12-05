# Container Image scannen op CVE's en genereren van SBOM met Trivy

Een GitHub Action voor het scannen van een container image op CVE's met behulp van Trivy, het genereren van een SBOM en het uploaden van de rapporten als artefact.

## Gebruik

```yaml
- name: Container Image scannen op CVE's en genereren van SBOM
  uses: ./.github/actions/scan-container-image-for-cves
  with:
    image: 'ghcr.io/brp-api/my-image:latest'
    trivy-version: 'v0.74.0'
```

## Input

| Parameter | Beschrijving | Vereist | Standaard |
|-------|-------------|---------|----------|
| `image` | Container image die moet worden gescand | Ja | |
| `trivy-version` | Versie van Trivy die moet worden gebruikt | Nee | `v0.74.0` |
| `artifact-name` | Naam van het workflow artefact waarin de rapporten worden geüpload | Nee | `trivy-image-report` |

## Wat doet deze action

1. Scant een container image met behulp van Trivy op kwetsbaarheden. Kwetsbaarheden waarvoor nog geen fix beschikbaar is, worden genegeerd (`ignore-unfixed`)
2. Schrijft het scanresultaat weg in JSON formaat
3. Converteert het scanresultaat in JSON formaat naar een tabel variant
4. Publiceert het scanresultaat in tabel formaat naar de workflow job summary
5. Genereert een SBOM van de container image in CycloneDX JSON formaat
6. Uploadt alle rapporten als één workflow artefact

De scan laat de workflow niet falen als er kwetsbaarheden worden gevonden (`exit-code: 0`). Beoordeel daarom zelf het scanrapport in de job summary of in het artefact.

## Artefact

De action uploadt altijd één artefact met de naam `${{ inputs.artifact-name }}`, ook als een eerdere stap mislukt. Het artefact bevat de volgende bestanden:
- `trivy-image-report.json` - CVE-scanrapport in JSON formaat
- `trivy-image-report.txt` - CVE-scanrapport in leesbaar tabel formaat
- `trivy-image-sbom.cdx.json` - SBOM van de container image in CycloneDX JSON formaat
