# Gode data, bedre KI?

Colab-arbeidsbøker til elevprosjektet «Gode data, bedre KI?». Elevene merker bilder fra koloskopi: polypp eller ingen synlig polypp. Så trener de én modell på elevenes merkelapper og én på ekspertenes, og sammenligner dem på de samme testbildene.

Arbeidsbøkene hører sammen med [kompendiet](Gode_data_bedre_KI.docx) (Word-fil), og tekstene i dem viser til delene der.

## Arbeidsbøkene

| Arbeidsbok | Hvem | Når | Åpne |
|---|---|---|---|
| 0 Klargjør data | veilederen | før besøket | [![Åpne i Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/stevenah/gode-data-bedre-ki/blob/main/colab/0_veileder_klargjor_data.ipynb) |
| 1 Merking og trening | elevene | dag 1 til 3 | [![Åpne i Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/stevenah/gode-data-bedre-ki/blob/main/colab/1_arbeidsbok_merking_og_trening.ipynb) |
| 2 Test | elevene | dag 4 og 5 | [![Åpne i Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/stevenah/gode-data-bedre-ki/blob/main/colab/2_arbeidsbok_test.ipynb) |

Hver som klikker på en lenke, får sin egen kopi av arbeidsboken. Ingen kan endre arbeidsbøkene her. Merkingen og resultatene lagres i Google Disk, så ingenting går tapt om du lukker arbeidsboken uten å lagre den.

Alle trenger en Google-konto. Første gang du kjører en celle, advarer Colab om at arbeidsboken ikke er laget av Google. Velg «Run anyway». Arbeidsbok 1 og 2 ber Colab om en GPU. Hvis Colab kjører uten, velg Runtime → Change runtime type → GPU i menyen.

## For veilederen

1. Åpne arbeidsbok 0 og kjør cellene ovenfra og ned. Gi Colab tilgang til Google Disk når du blir spurt. Arbeidsboken lager mappen `gode_data_veileder` i Google Disk.
2. Kjør `del_ut(1)` i den siste cellen. Da får mappen `gode_data` alt elevene trenger til dag 1.
3. Del mappen `gode_data` med elevene, med redigeringstilgang.
4. Gi hver elev et elevnummer fra 1 til antallet elever (`ANTALL_ELEVER` i arbeidsbok 0).
5. Kjør `del_ut(2)` på dag 2, når elevlisten er låst, og `del_ut(3)` på dag 4. Mappen `0_bare_veileder` deles aldri ut.

Prøv gjerne hele løpet selv før besøket.

## For elevene

1. Åpne «Delt med meg» i Google Disk, høyreklikk mappen `gode_data` og velg «Legg til snarvei i Disk», slik at den ligger i «Min disk».
2. Åpne arbeidsbok 1 med lenken over, og skriv elevnummeret ditt i `ELEV_NR`.
3. Kjør alltid de to første cellene først. Gi Colab tilgang til Google Disk når du blir spurt.

## Bildene

Bildene er fra Kvasir-datasettet og ligger ikke her. Arbeidsbok 0 henter dem. Kvasir kan brukes til forskning og undervisning. Oppgi kilden:

Pogorelov, K. mfl. (2017). KVASIR: A Multi-Class Image Dataset for Computer Aided Gastrointestinal Disease Detection. *Proceedings of the 8th ACM on Multimedia Systems Conference*, 164–169. https://doi.org/10.1145/3083187.3083212
