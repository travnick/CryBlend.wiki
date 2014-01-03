In CryBlend there are following version rules for releases:
* version number has format **major**.**minor**.**release**
* **major** - incremented on big releases or after agreement with other members.
* **minor** - incremented in every release.
* **release** - incremented in every bugfix for given minor release.

Release candidate version rules:
* version number has format **major**.**minor**.rc-**build**
* **build** - incremented in every commit in release branch.

Develop version rules:
* version number has format **major**.**minor**.**release**.**build**.**dev**
* **build** - incremented with every feature (or commit but not clear how to merge features) To be clarified.
* **dev** - constant string to indicate development version