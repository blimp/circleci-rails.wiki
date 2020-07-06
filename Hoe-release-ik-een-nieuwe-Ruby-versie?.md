Voor je begint moet je Docker Desktop installeren. De Homebrew versie ontbreekt enkele handigheidjes die je niet zelf wil regelen.

1. `cd` naar de root van deze repo.
2. Pas `Dockerfile` aan met de gewenste Ruby versie. De versie die we nodig hebben op moment van schrijven is **2.6.6**. Indien je wil opzoeken welke ruby versies Circle CI beschikbaar maakt, kan je deze opzoeken [via hun Docker Hub pagina](https://hub.docker.com/r/circleci/ruby/tags?page=1&name=2.6.6). Gebruik de filter om naar specifieke versies te zoeken.
3. Maak de docker image aan op basis van de lokale Dockerfile. We geven die als naam de nieuwe versienummer mee:
```bash
docker build -t blimpimages/circleci-rails:2.6.6 .
```
4. Controleer de Ruby versie v/d container door een commando in de image uit te voeren:
```bash
$ docker run blimpimages/circleci-rails:2.6.6 ruby -v
ruby 2.6.6p206 (2019-10-01 revision 67816) [x86_64-linux]
```
5. Exit de container met `exit`. Tag de image met de nieuwe versienummer. Stel deze gelijk aan de ruby versie die we gebruiken, om verwarring te vermijden:
```bash
docker tag blimpimages/circleci-rails:2.6.6 blimpimages/circleci-rails:2.6.6
```
6. Push naar Docker hub **met de juiste tag**. Dit uploadt de gebuilde container en zorgt ervoor dat je `.circleci/config.yml` in je project kan aanpassen dat deze `blimpimages/circleci-rails:2.6.6` gebruikt.  
**Caveat**. Wanneer je pusht zonder tag referentie komt je push terecht in de _latest_ tag. Dat kan problemen  geven wanneer een project _latest_ gebruikt, maar de geüpdate ruby versie niet aankan. Specifieer daarom **altijd** een tag:
```bash
docker push blimpimages/circleci-rails:2.6.6
```

7. Vergeet je wijzigingen aan de repo niet te committen! Maak ook een git release met een 2.6.6 tag.

## Hoe kan ik de 'latest' tag vervangen door de laatste versie in Docker Hub?
Doe alle bovenstaande stappen, maar gebruik "latest" i.p.v. de Ruby versienummer.
