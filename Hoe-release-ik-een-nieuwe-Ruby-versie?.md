* Pas `Dockerfile` aan met de gewenste Ruby versie.
* `cd` naar de folder waar de Dockerfile instaat, indien nodig.
* Maak de docker image aan via `docker build -t blimpimages/circleci-rails .`.
* Run de image in een nieuwe container om te zien of alles werkt met `docker run blimpimages/circleci-rails. Geen output is normaal, bij problemen krijg je normaliter de nodige errors.
* Tag de image met de nieuwe versienummer via `docker tag blimpimages/circleci-rails blimpimages/circleci-rails:2.4.5`.
* Pushen naar Docker hub **met de juiste tag**: `docker push blimpimages/circleci-rails:2.4.5`. Wanneer je pusht zonder tag referentie komt je push terecht in de _latest_ tag (wat problemen kan geven wanneer een project _latest_ gebruikt, maar de geüpdate ruby versie niet aankan).