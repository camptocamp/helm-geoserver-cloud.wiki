- si t'as plusieures versions de helm, il faut set la variable d'environnement HELM pour qu'elle pointe sur le binaire correspondant à helm V3: `export HELM=<ton_binaire_helm_v_3`
- faire deux coups de sed  (remplacer le remplacable accordingly):
```
sed -i 's,0.0.41,0.0.42,g' Chart.yaml README.md tests/chart/Chart.yaml
sed -i 's,RC25,RC26,g' Chart.yaml README.md tests/chart/Chart.yaml
```
mettre à jour le submodule de config:
```
cd submodule_config
git checkout master
git pull
git checkout v1.0-RC26 # prendre le bon tag hein ;)
cd ..
```
- mettre à jour le fichier de tests/expected.yaml: `make -e gen-expected` ( le `-e` n'est nécessaire que si tu as setté `HELM` )
- commit, push, PR, attendre que les tests passent, demander à Stéphane si il y a une bourde avec c2cciutls-etc, merger la PR
- faire un tag sur master et le pousser:
```
git checkout master
git pull
git tag  0.0.42
git push origin 0.0.42
```