Voor je begint moet je Docker For Mac (DFM) installeren. De Homebrew versie ontbreekt enkele handigheidjes die de CLI tool van DFM ontbreekt.

1. Pas `Dockerfile` aan met de gewenste Ruby versie.
2. `cd` naar de folder waar de Dockerfile instaat, indien nodig.
3. Maak de docker image aan:
```bash
docker build -t blimpimages/circleci-rails .
```
4. Run de image in een nieuwe, interactieve container om te zien of alles werkt:
```bash
$ docker run -it blimpimages/circleci-rails
$ ruby -v
ruby 2.4.5p335 (2018-10-18 revision 65137) [x86_64-linux]
```
5. Exit de container met `exit`. Tag de image met de nieuwe versienummer:
```bash
docker tag blimpimages/circleci-rails blimpimages/circleci-rails:2.4.5
```
6. Pushen naar Docker hub **met de juiste tag**. Dit pusht de volledige, gebuilde container door naar Wanneer je pusht zonder tag referentie komt je push terecht in de _latest_ tag (wat problemen kan geven wanneer een project _latest_ gebruikt, maar de geüpdate ruby versie niet aankan):
```bash
docker push blimpimages/circleci-rails:2.4.5
```