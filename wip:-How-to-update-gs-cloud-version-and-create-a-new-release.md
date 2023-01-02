### Prerequisites
* `helm` V3 is installed. If needed, follow README at https://github.com/camptocamp/private-geo-charts
* If you have several versions of helm installed, you should set the HELM environment variable to point to a Helm V3 installation: `export HELM=<ton_binaire_helm_v_3`

### Update chart and README
The quickest way is to use `sed`, in this example we are updating from Chart version 41 to 42 and from GeoServer-Cloud version from RC25 to RC26:
```
sed -i 's,0.0.41,0.0.42,g' Chart.yaml README.md tests/chart/Chart.yaml
sed -i 's,RC25,RC26,g' Chart.yaml README.md tests/chart/Chart.yaml
```

### submodule_config
In this example, we update to GS-Cloud RC26; adapt the command according to your need:
```
cd submodule_config
git checkout master
git pull
git checkout v1.0-RC26
cd ..
```

### Final steps
* update the file `tests/expected.yaml`as follows: `make -e gen-expected` (the option `-e` is only necessary if the `HELM` environment variable is set)
* create a branch; commit, push, do a pull request, and wait for CI test results. 
* if the CI is successful, merge the pull request
* create a tag on master and push it. In this example, we are creating a new release 0.0.42, update the commands as needed:
```
git checkout master
git pull
git tag 0.0.42
git push origin 0.0.42
```