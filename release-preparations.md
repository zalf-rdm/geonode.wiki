# Todos at new release
This guides you on howto prepare a new zalf/geonode update.

## GeoNode Mapstore Client

* create a new protected branch, named after the going to release of the version e.g. geonode-mapstore-client-v4.4.3+zalf00X
* update repository variables for build image names: 
  * `MAIN_PACKAGE_NAME`: set this to new main branch version (zalf-django-geonode-mapstore-client-test)
  * `PRODUCTION_PACKAGE_NAME`: set this production package name (zalf-django-geonode-mapstore-client)
  * `PRODUCTION_BRANCH`: set this to new production branch (GeoNode-Mapstore-Client-v5.0.3-zalf00X)
  * `PRODUCTION_VERSION`: version tag for production (5.0.3)
* create a new protected branch, named after the going to release of the version e.g. GeoNode-Mapstore-Client-v5.0.3-zalf00X
* create release from the new branch
* clean up branches

## GeoNode

* update repository variables for build image names: 
  * `MAIN_IMAGE_NAME`: set this to new main branch version (v5.1.1-zalf001.testing)
  * `PRODUCTION_IMAGE_NAME`: set this to new production version (v5.0.3-zalf001)
  * `PRODUCTION_BRANCH`: set this to new production branch (GeoNode-v5.0.3-zalf00X)
* set correct release build for mapstore client in `pyproject.toml`
* create a new protected branch, named after the going to release of the version e.g. GeoNode-v4.4.3-zalf00X
* clean up branches
* create release from the new branch