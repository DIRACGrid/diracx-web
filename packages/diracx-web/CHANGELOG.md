# Changelog

## [0.1.0-a13](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a12...v0.1.0-a13) (2026-12-21)


### Features

* migrate packages/diracx-web from Next.js to Vite ([#511](https://github.com/DIRACGrid/diracx-web/issues/511)) ([67c8030](https://github.com/DIRACGrid/diracx-web/commit/67c80308678c99796e0686955f6b7c74aaf2a785))


### Bug Fixes

* **deps:** update dependency postcss to v8.5.23 [security] ([0e9bdc5](https://github.com/DIRACGrid/diracx-web/commit/0e9bdc53ff05b5becd3725794eb523d014e308ac))
* **deps:** update dependency postcss to v8.5.23 [security] ([d71ece2](https://github.com/DIRACGrid/diracx-web/commit/d71ece2b583ae2709f70951220fb3d36d027ca13))
* **deps:** update node.js to v26 ([4ff0bad](https://github.com/DIRACGrid/diracx-web/commit/4ff0bad1627cd8edfaadc578206c030e40479036))
* **deps:** update node.js to v26 ([fc574f4](https://github.com/DIRACGrid/diracx-web/commit/fc574f4983ed22a45e1fdf34411a92cf6b64baed))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a12 to ^0.1.0-a13

## [0.1.0-a12](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a11...v0.1.0-a12) (2026-11-24)


### ⚠ BREAKING CHANGES

* **jobmonitor:** the tuple-based fetcher export is gone from @dirac-grid/diracx-web-components/hooks; use the object-based fetcher from @dirac-grid/diracx-web-components/services instead. Operators.EGUALS is renamed Operators.EQUALS, and the DataTable API changed with the module split.

### Bug Fixes

* **cypress:** update job submission status code assertion to 201 ([#508](https://github.com/DIRACGrid/diracx-web/issues/508)) ([01ab5cc](https://github.com/DIRACGrid/diracx-web/commit/01ab5cce6a5425cf9ccc025b2de9d763ba781468))
* **deps:** update dependency sharp to ^0.35.0 [security] ([7d99f92](https://github.com/DIRACGrid/diracx-web/commit/7d99f92263d79d1d6bbbac7cb79b5a394ec49086))
* **deps:** update dependency sharp to ^0.35.0 [security] ([8e0b70e](https://github.com/DIRACGrid/diracx-web/commit/8e0b70ec8491105b335ede591630b910cd6c2a1d))


### Code Refactoring

* **jobmonitor:** virtualized DataTable split, SearchBar decomposition, context split, SWR tuning ([#498](https://github.com/DIRACGrid/diracx-web/issues/498)) ([0395577](https://github.com/DIRACGrid/diracx-web/commit/03955777f66377dd8222a449cc28d626f717be1f))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a11 to ^0.1.0-a12

## [0.1.0-a11](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a10...v0.1.0-a11) (2026-04-20)


### Features

* add aria-label to make app more accessible ([496184d](https://github.com/DIRACGrid/diracx-web/commit/496184dc3f3ba66bd0049a3bcce379466c06cfb5))
* add input/output sandbox download support ([27a6b8d](https://github.com/DIRACGrid/diracx-web/commit/27a6b8d1920cc638dcafd2874624c6a6f933ef36))
* avoid re fetching the jobs when switching from an app to another ([9cb7bf6](https://github.com/DIRACGrid/diracx-web/commit/9cb7bf6dff379666c1cbc109e8281c1aae402333))
* move from sunburst to pie chart ([0b9d5d2](https://github.com/DIRACGrid/diracx-web/commit/0b9d5d265a80d46e84b1100152d46441da099974))


### Bug Fixes

* adjust e2e tests ([8d814de](https://github.com/DIRACGrid/diracx-web/commit/8d814de9a07a1d52c37c8cfc368150fd9682eaa8))
* **deps:** update dependency @types/node to v24 ([055109d](https://github.com/DIRACGrid/diracx-web/commit/055109d279fa0b51b4e930148fcd525a6d8ff77b))
* **deps:** update dependency @types/node to v24.11.0 ([1010bc0](https://github.com/DIRACGrid/diracx-web/commit/1010bc0d16c07940fa09119610086f9855334e2b))
* **deps:** update dependency @types/node to v24.12.0 ([c25ea9e](https://github.com/DIRACGrid/diracx-web/commit/c25ea9eaae308cc1b4051bfa3cb3312fea8e40b5))
* **deps:** update dependency next to v15.5.10 [security] ([5b93bca](https://github.com/DIRACGrid/diracx-web/commit/5b93bcae99dd0a2d044a00c0880bac113c3ccc06))
* **deps:** update dependency next to v16.1.7 [security] ([ac25a3d](https://github.com/DIRACGrid/diracx-web/commit/ac25a3dc817b6d64a1b1f3b545007bcadc4dd7d6))
* **deps:** update dependency postcss to v8.5.8 ([36c25c3](https://github.com/DIRACGrid/diracx-web/commit/36c25c3f47164d9230a09cc0c71519b5e65d78e1))
* **deps:** update material-ui monorepo ([6b12dca](https://github.com/DIRACGrid/diracx-web/commit/6b12dca8775c68c2e0743abbaf772fd6883b5cc2))
* **deps:** update nextjs monorepo to v16 ([c2cbdb3](https://github.com/DIRACGrid/diracx-web/commit/c2cbdb3f9323fca95a4d77b617e1fb5d29a61992))
* **deps:** update npm dependencies (non-major) ([c7dec96](https://github.com/DIRACGrid/diracx-web/commit/c7dec965a18b56d534eefa4d64baa4bb08c953fe))
* **deps:** update npm dependencies (non-major) ([61643c0](https://github.com/DIRACGrid/diracx-web/commit/61643c0e297137cd64eac7d32b641e8e39efe01e))
* **deps:** update react monorepo ([cb03f7f](https://github.com/DIRACGrid/diracx-web/commit/cb03f7f5204d92af7267b3b63ef4fa33ad805d48))
* issue [#412](https://github.com/DIRACGrid/diracx-web/issues/412) ([5b6b1b2](https://github.com/DIRACGrid/diracx-web/commit/5b6b1b2fad260094d2848042a85dd0dc4257d0e3))
* issue [#412](https://github.com/DIRACGrid/diracx-web/issues/412) ([ccce03c](https://github.com/DIRACGrid/diracx-web/commit/ccce03c5a1db2b4e71458d0a3103e2d21e0b06d5))
* make ui more compact overall ([49ed4fa](https://github.com/DIRACGrid/diracx-web/commit/49ed4fa8cf5e78faa6887c72c7bbf535d0cf4c68))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a10 to ^0.1.0-a11

## [0.1.0-a10](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a9...v0.1.0-a10) (2025-08-25)


### Features

* improve the searchBar for other modules ([eed3ade](https://github.com/DIRACGrid/diracx-web/commit/eed3adede020abd7dab64e80b6f4410c57312f46))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a9 to ^0.1.0-a10

## [0.1.0-a9](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a8...v0.1.0-a9) (2025-08-13)


### Features

* pie chart for Job Monitor ([c589a96](https://github.com/DIRACGrid/diracx-web/commit/c589a962ee5ab547d0d17437d568f7fc253378a4))
* pie chart for Job Monitor ([2f5998a](https://github.com/DIRACGrid/diracx-web/commit/2f5998a7c3b6f5480e7397ea0918d27d6859fedb))


### Bug Fixes

* review suggestions ([cf0fec0](https://github.com/DIRACGrid/diracx-web/commit/cf0fec08e014246fc30fea948c9c0a106170909d))
* tests and change the source in the request ([dc06d4e](https://github.com/DIRACGrid/diracx-web/commit/dc06d4ebd3a385143bea6a3a281fe8d7f1c6c8cd))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a8 to ^0.1.0-a9

## [0.1.0-a8](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a7...v0.1.0-a8) (2025-07-17)


### Bug Fixes

* prevent abuse of redirect behavior ([7e00d98](https://github.com/DIRACGrid/diracx-web/commit/7e00d983f434910ad90f93a0813ab86edf555e7a))
* prevent abuse of redirect behavior ([eba3b7b](https://github.com/DIRACGrid/diracx-web/commit/eba3b7bc4f9d394074215986e6d3c15b546b25d5))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a7 to ^0.1.0-a8

## [0.1.0-a7](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a6...v0.1.0-a7) (2025-07-16)


### Features

* new Search Bar for the Job Monitor ([4bbc9a9](https://github.com/DIRACGrid/diracx-web/commit/4bbc9a97c8bb4dd324e550847813ec4789599423))
* new Search Bar for the Job Monitor ([8c759ae](https://github.com/DIRACGrid/diracx-web/commit/8c759ae3ec4ac9dca44b0ca74739e1b6df2ec5b2))


### Bug Fixes

* gubbins tests ([e4e2b00](https://github.com/DIRACGrid/diracx-web/commit/e4e2b005c131c14b570a5f7fea3332cbb19a6041))
* remove the second definition of the application provider ([818adc6](https://github.com/DIRACGrid/diracx-web/commit/818adc6e9e15127f6dd694f13db6334301731db5))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a6 to ^0.1.0-a7

## [0.1.0-a6](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a5...v0.1.0-a6) (2025-05-28)


### Features

* add share and import features ([51d243c](https://github.com/DIRACGrid/diracx-web/commit/51d243c5e866e0e245e2a0f502100eea05df9284))
* add share and import features ([a909cde](https://github.com/DIRACGrid/diracx-web/commit/a909cded56ab32cb332c7afab8ef258b1d65add5))
* handle outdated imported states with automatic structure update ([b0ba08c](https://github.com/DIRACGrid/diracx-web/commit/b0ba08cc8a1a7e76ceb520c391983cccd155b1ca))
* handle outdated imported states with automatic structure update ([c4bf803](https://github.com/DIRACGrid/diracx-web/commit/c4bf803681207052fff81d0663ee0b53835d93dd))
* move FilterToolbar from DataTable to JobMonitor + remove filters from URL ([9d208cd](https://github.com/DIRACGrid/diracx-web/commit/9d208cde8d33b0e7b3f8ea055c3ce2aa2930204d))
* use FilterToolbar from JobMonitor instead of from DataTable ([2e9618e](https://github.com/DIRACGrid/diracx-web/commit/2e9618e485077edfc5b0a39dc2d5e0867e93940e))


### Bug Fixes

* remove the dashboard from the url and remove the BaseApp ([e429b91](https://github.com/DIRACGrid/diracx-web/commit/e429b911fd74233c156ea9fc51daa0b5bbadb2c7))
* remove the dashboard from the url and remove the BaseApp ([49fc56c](https://github.com/DIRACGrid/diracx-web/commit/49fc56c41abd51ad81710084dc7fad7f3765477a))
* review suggestions ([2116630](https://github.com/DIRACGrid/diracx-web/commit/211663064539cc5311393a68f796c70a977713d5))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a5 to ^0.1.0-a6

## [0.1.0-a5](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a4...v0.1.0-a5) (2025-05-09)


### Features

* create the  error component ([d3a3235](https://github.com/DIRACGrid/diracx-web/commit/d3a32355989eed0a104a9d2435f89b682b9cc686))
* new rules in lint config and fix ([d22f74d](https://github.com/DIRACGrid/diracx-web/commit/d22f74d70f4f58284f176637d3c740511b2512fb))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a4 to ^0.1.0-a5

## [0.1.0-a4](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a3...v0.1.0-a4) (2025-04-02)


### Features

* enable remote backend connection ([e842821](https://github.com/DIRACGrid/diracx-web/commit/e842821260917a88fd569679cd578179d65794e3))
* enable remote backend connection ([c083d9a](https://github.com/DIRACGrid/diracx-web/commit/c083d9aeca398295860f9212b0401fbe73172ae2))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a3 to ^0.1.0-a4

## [0.1.0-a3](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a2...v0.1.0-a3) (2024-12-20)


### Features

* **CI:** add extension tests within the CI ([b51fb3a](https://github.com/DIRACGrid/diracx-web/commit/b51fb3a403fa451f85a271cb23baaa69f16bb0eb))
* **DataTable:** resize, hide/show columns and more features... ([594b21a](https://github.com/DIRACGrid/diracx-web/commit/594b21ab92f3f859789c583b4442f9ce4c2bd325))
* **dependencies:** upgrade to eslint9 (nextjs15 and mui6) ([0d456bf](https://github.com/DIRACGrid/diracx-web/commit/0d456bf512dc64e82a4efc66842205fdf04f1711))
* **extension:** add the OwnerMonitor component ([9c9dbe3](https://github.com/DIRACGrid/diracx-web/commit/9c9dbe33789cd3ff7ffdbe984b90c3afff5c5a3d))
* **extension:** use the local diracx-web-components ([dc93692](https://github.com/DIRACGrid/diracx-web/commit/dc936920f9e49a13e02060d796f6ab152be37126))
* **management:** drop lerna and restructure a bit the monorepo ([752af22](https://github.com/DIRACGrid/diracx-web/commit/752af227b2ad0a55208d600c2a7025fff6ed7ade))
* **style:** make the code more consistent ([f3927ee](https://github.com/DIRACGrid/diracx-web/commit/f3927ee87a100f482e7cf93ce8b82e390c96e7fb))


### Bug Fixes

* **e2e:** adapt cypress tests ([eeceb59](https://github.com/DIRACGrid/diracx-web/commit/eeceb59cd6cee1a772c92fcead48e229f67996c1))
* **JobDataService:** api breaking changes ([7e91084](https://github.com/DIRACGrid/diracx-web/commit/7e91084d77f1a8f33d6943c431fa23faeb31b3e1))
* tsup and eslint errors ([32c3a83](https://github.com/DIRACGrid/diracx-web/commit/32c3a8343aef76ab079be9a2f341bc75249ddd32))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a2 to ^0.1.0-a3

## [0.1.0-a2](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a1...v0.1.0-a2) (2024-08-26)


### Features

* adapt release-please config and use npm org scope ([920dad0](https://github.com/DIRACGrid/diracx-web/commit/920dad0e936f748a743c659f83356893ba37fb6c))
* group context providers into one ([5f678b9](https://github.com/DIRACGrid/diracx-web/commit/5f678b97c47ff4b4f72729c6bcec83b0b6257eb9))
* lerna monorepo and npm workspaces, component library ([0c37eb2](https://github.com/DIRACGrid/diracx-web/commit/0c37eb20cd3957fcabbf787dcd93be5cf4221f22))
* move jest tests to components library ([5a88a3c](https://github.com/DIRACGrid/diracx-web/commit/5a88a3ce9590b1173c34b043a04a9d403f71ed9d))
* remove NextJs deps & add Navigation Context ([060b57d](https://github.com/DIRACGrid/diracx-web/commit/060b57d86290162f7079271c3ea8f8abdf63d211))


### Bug Fixes

* apply PR suggestions ([573de5e](https://github.com/DIRACGrid/diracx-web/commit/573de5e3278b5561d6b6a3770c51161931ec3320))
* apply PR suggestions ([ac52c81](https://github.com/DIRACGrid/diracx-web/commit/ac52c81d84347b79c5c161d418dc10dcb9d02df7))
* husky hooks and lint-staged ([e0c72ad](https://github.com/DIRACGrid/diracx-web/commit/e0c72adbc1d523d06c101e9f8818e7bcfc882faa))
* wrong lib exports, Dockerfile not in root dir ([67160ae](https://github.com/DIRACGrid/diracx-web/commit/67160ae51908c9bfae2ce953767251a29ba7457e))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * @dirac-grid/diracx-web-components bumped from ^0.1.0-a1 to ^0.1.0-a2
