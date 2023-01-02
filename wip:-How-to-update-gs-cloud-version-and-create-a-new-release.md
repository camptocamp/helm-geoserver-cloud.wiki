### Prerequisites
* `helm` V3 is installed. If needed, follow README at https://github.com/camptocamp/private-geo-charts
* If you have several versions of helm installed, you should set the HELM environment variable to point to a Helm V3 installation: `export HELM=<ton_binaire_helm_v_3`

### Update chart and README
The quickest way is to use `sed`, in this example we are updating from Chart version 41 to 42 and from GeoServer-Cloud version from RC25 to RC26:
```
sed -i 's,0.0.41,0.0.42,g' Chart.yaml README.md tests/chart/Chart.yaml
sed -i 's,RC25,RC26,g' Chart.yaml README.md tests/chart/Chart.yaml
```

### submodule_config:
```
cd submodule_config
git checkout master
git pull
git checkout v1.0-RC26 # prendre le bon tag hein ;)
cd ..
```

### Final steps
- mettre à jour le fichier de tests/expected.yaml: `make -e gen-expected` ( le `-e` n'est nécessaire que si tu as setté `HELM` )
- commit, push, PR, attendre que les tests passent, demander à Stéphane si il y a une bourde avec c2cciutls-etc, merger la PR
- faire un tag sur master et le pousser:
```
git checkout master
git pull
git tag  0.0.42
git push origin 0.0.42
```