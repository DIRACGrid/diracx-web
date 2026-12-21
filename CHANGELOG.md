# Changelog

## [0.1.0-a13](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a12...v0.1.0-a13) (2026-12-21)


### Features

* migrate packages/diracx-web from Next.js to Vite ([#511](https://github.com/DIRACGrid/diracx-web/issues/511)) ([67c8030](https://github.com/DIRACGrid/diracx-web/commit/67c80308678c99796e0686955f6b7c74aaf2a785))


### Bug Fixes

* **deps:** update dependency @atlaskit/pragmatic-drag-and-drop to v4 ([8882e7b](https://github.com/DIRACGrid/diracx-web/commit/8882e7b821adc30299c53974c83fbd324d84b43d))
* **deps:** update dependency @atlaskit/pragmatic-drag-and-drop to v4 ([4fd7ed9](https://github.com/DIRACGrid/diracx-web/commit/4fd7ed996cfde58f10b992af7f58966449894c9b))
* **deps:** update dependency @atlaskit/pragmatic-drag-and-drop-hitbox to v3 ([d36a615](https://github.com/DIRACGrid/diracx-web/commit/d36a61519aeeba023fa925442097e77aa2efbc3a))
* **deps:** update dependency @atlaskit/pragmatic-drag-and-drop-hitbox to v3 ([5d1799a](https://github.com/DIRACGrid/diracx-web/commit/5d1799a00a8e289bd94d1c1993a58c054f19c170))
* **deps:** update dependency @atlaskit/pragmatic-drag-and-drop-react-drop-indicator to v4 ([b3b1464](https://github.com/DIRACGrid/diracx-web/commit/b3b1464293da1d6e7c517158f2608c2b877c7ce6))
* **deps:** update dependency @atlaskit/pragmatic-drag-and-drop-react-drop-indicator to v4 ([1b07681](https://github.com/DIRACGrid/diracx-web/commit/1b076814554f5591e8d96dd91d13053ba34dea84))
* **deps:** update dependency postcss to v8.5.23 [security] ([0e9bdc5](https://github.com/DIRACGrid/diracx-web/commit/0e9bdc53ff05b5becd3725794eb523d014e308ac))
* **deps:** update dependency postcss to v8.5.23 [security] ([d71ece2](https://github.com/DIRACGrid/diracx-web/commit/d71ece2b583ae2709f70951220fb3d36d027ca13))
* **deps:** update node.js to v26 ([4ff0bad](https://github.com/DIRACGrid/diracx-web/commit/4ff0bad1627cd8edfaadc578206c030e40479036))
* **deps:** update node.js to v26 ([fc574f4](https://github.com/DIRACGrid/diracx-web/commit/fc574f4983ed22a45e1fdf34411a92cf6b64baed))

## [0.1.0-a12](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a11...v0.1.0-a12) (2026-11-24)


### ⚠ BREAKING CHANGES

* **jobmonitor:** the tuple-based fetcher export is gone from @dirac-grid/diracx-web-components/hooks; use the object-based fetcher from @dirac-grid/diracx-web-components/services instead. Operators.EGUALS is renamed Operators.EQUALS, and the DataTable API changed with the module split.
* **packaging:** react, react-dom, @mui/material, @mui/icons-material, @emotion/react, @emotion/styled, @axa-fr/react-oidc and swr are now peerDependencies and must be installed by the consuming application. Deep imports that relied on the removed per-directory package.json stubs must use the documented subpath exports instead.

### Bug Fixes

* **ci:** drop the duplicated checkout `with:` keys in gubbins-test ([5b15618](https://github.com/DIRACGrid/diracx-web/commit/5b15618e722c20bb80826cf35620b2ee58497e80))
* **cypress:** update job submission status code assertion to 201 ([#508](https://github.com/DIRACGrid/diracx-web/issues/508)) ([01ab5cc](https://github.com/DIRACGrid/diracx-web/commit/01ab5cce6a5425cf9ccc025b2de9d763ba781468))
* default documentation URL to diracx.diracgrid.org ([b3eac9c](https://github.com/DIRACGrid/diracx-web/commit/b3eac9c1f347ad44dc6317ff0ad35e9c8a287b52))
* default documentation URL to diracx.diracgrid.org ([13bf04f](https://github.com/DIRACGrid/diracx-web/commit/13bf04f6a546ff5aafc6e86096513bee4577d148))
* **deps:** update dependency sharp to ^0.35.0 [security] ([7d99f92](https://github.com/DIRACGrid/diracx-web/commit/7d99f92263d79d1d6bbbac7cb79b5a394ec49086))
* **deps:** update dependency sharp to ^0.35.0 [security] ([8e0b70e](https://github.com/DIRACGrid/diracx-web/commit/8e0b70ec8491105b335ede591630b910cd6c2a1d))
* **diracx-web-components:** bump build target to es2020 ([#510](https://github.com/DIRACGrid/diracx-web/issues/510)) ([bc32a51](https://github.com/DIRACGrid/diracx-web/commit/bc32a514d5bea82eef0136da2cf331c66c4494d3))
* **diracx-web-components:** exclude tsup.config.ts from lint-staged type checks ([#509](https://github.com/DIRACGrid/diracx-web/issues/509)) ([1594a9c](https://github.com/DIRACGrid/diracx-web/commit/1594a9c52af2d66fe6da2dadee0259cffa575077))
* **packaging:** make the component library consumable outside the monorepo ([#496](https://github.com/DIRACGrid/diracx-web/issues/496)) ([6cd3e80](https://github.com/DIRACGrid/diracx-web/commit/6cd3e80c98950a1d0f4ec8d8efa10c9ff523b08e))


### Code Refactoring

* **jobmonitor:** virtualized DataTable split, SearchBar decomposition, context split, SWR tuning ([#498](https://github.com/DIRACGrid/diracx-web/issues/498)) ([0395577](https://github.com/DIRACGrid/diracx-web/commit/03955777f66377dd8222a449cc28d626f717be1f))

## [0.1.0-a11](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a10...v0.1.0-a11) (2026-04-20)


### Features

* add aria-label to make app more accessible ([496184d](https://github.com/DIRACGrid/diracx-web/commit/496184dc3f3ba66bd0049a3bcce379466c06cfb5))
* add input/output sandbox download support ([27a6b8d](https://github.com/DIRACGrid/diracx-web/commit/27a6b8d1920cc638dcafd2874624c6a6f933ef36))
* avoid re fetching the jobs when switching from an app to another ([9cb7bf6](https://github.com/DIRACGrid/diracx-web/commit/9cb7bf6dff379666c1cbc109e8281c1aae402333))
* move from sunburst to pie chart ([0b9d5d2](https://github.com/DIRACGrid/diracx-web/commit/0b9d5d265a80d46e84b1100152d46441da099974))


### Bug Fixes

* adapt search bar to review comments ([e433439](https://github.com/DIRACGrid/diracx-web/commit/e433439f8379517606d4d7e5b06d35fb0636b088))
* adjust e2e tests ([8d814de](https://github.com/DIRACGrid/diracx-web/commit/8d814de9a07a1d52c37c8cfc368150fd9682eaa8))
* **deps:** update dependency @atlaskit/pragmatic-drag-and-drop-react-drop-indicator to v3 ([876a3c5](https://github.com/DIRACGrid/diracx-web/commit/876a3c51f450e3af70edacc25515d5fe208eb100))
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
* make job history more compact ([62e48a4](https://github.com/DIRACGrid/diracx-web/commit/62e48a48e7b7c42344f20203e0e7846df35279d0))
* make ui more compact overall ([49ed4fa](https://github.com/DIRACGrid/diracx-web/commit/49ed4fa8cf5e78faa6887c72c7bbf535d0cf4c68))
* **oidc:** revoke only refresh token ([7eb3fd4](https://github.com/DIRACGrid/diracx-web/commit/7eb3fd432960374a3a8ce80696726a20eba8f0c7))
* **oidc:** revoke only refresh token ([209c4ec](https://github.com/DIRACGrid/diracx-web/commit/209c4ec7915324aba6ec5987849d5781dec86266))
* **searchbar:** datetime issues and ux for numerical values ([2708235](https://github.com/DIRACGrid/diracx-web/commit/2708235383fdec5f10b01905c682874534345673))
* update when columns change and feat: rightClick on the sunburst ([cdab963](https://github.com/DIRACGrid/diracx-web/commit/cdab96348fe00dc43cab29e611ba5491db6f8dd9))

## [0.1.0-a10](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a9...v0.1.0-a10) (2025-08-25)


### Features

* improve the searchBar for other modules ([eed3ade](https://github.com/DIRACGrid/diracx-web/commit/eed3adede020abd7dab64e80b6f4410c57312f46))


### Bug Fixes

* **tests:** resolve unrecognized jest-dom types in TypeScript ([852d5d1](https://github.com/DIRACGrid/diracx-web/commit/852d5d1428aa8ffdb09116fc641ae69570be738e))

## [0.1.0-a9](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a8...v0.1.0-a9) (2025-08-13)


### Features

* allows to hide the footer of the datatable ([6cde6a7](https://github.com/DIRACGrid/diracx-web/commit/6cde6a791e99694284351ed1f014d21c464c95d9))
* datatable checkbox can be removed ([8e2427c](https://github.com/DIRACGrid/diracx-web/commit/8e2427c0a653ac146a1b4c97d4ff97b24e41e52c))
* hover effect on the row, user can pin a column ([175d933](https://github.com/DIRACGrid/diracx-web/commit/175d93394c56b76536454d69e8e2b57e0c46be78))
* improve the pin feature ([f402641](https://github.com/DIRACGrid/diracx-web/commit/f402641ff57e67f2036736878a32a2e289bc04fe))
* pie chart for Job Monitor ([c589a96](https://github.com/DIRACGrid/diracx-web/commit/c589a962ee5ab547d0d17437d568f7fc253378a4))
* pie chart for Job Monitor ([2f5998a](https://github.com/DIRACGrid/diracx-web/commit/2f5998a7c3b6f5480e7397ea0918d27d6859fedb))


### Bug Fixes

* missing color for non-referenced status ([607e1ab](https://github.com/DIRACGrid/diracx-web/commit/607e1ab5436e33f53a54777e5955e1cc6579fcca))
* review suggestions ([cf0fec0](https://github.com/DIRACGrid/diracx-web/commit/cf0fec08e014246fc30fea948c9c0a106170909d))
* review suggestions ([c8a8a67](https://github.com/DIRACGrid/diracx-web/commit/c8a8a67f1d4ecd86ad9c159b9177060e8f516795))
* tests and change the source in the request ([dc06d4e](https://github.com/DIRACGrid/diracx-web/commit/dc06d4ebd3a385143bea6a3a281fe8d7f1c6c8cd))
* the id can't be a number, the toolbar element should be optional ([cbf5372](https://github.com/DIRACGrid/diracx-web/commit/cbf537211c9f44fe2a348f81ad714a310e4dd1f2))
* use Others only when there is more than 1 small category ([254368b](https://github.com/DIRACGrid/diracx-web/commit/254368b5648e5853c9a0e59f1c2bb341017e21bc))
* use the new API and fix the job monitor ([7a42941](https://github.com/DIRACGrid/diracx-web/commit/7a42941317e66ebf89479b275606c6e1608d807f))
* use the status endpoint instead of delete ([4d3f322](https://github.com/DIRACGrid/diracx-web/commit/4d3f322778b3a5d09264180adf8a8cb3515e211f))

## [0.1.0-a8](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a7...v0.1.0-a8) (2025-07-17)


### Bug Fixes

* prevent abuse of redirect behavior ([7e00d98](https://github.com/DIRACGrid/diracx-web/commit/7e00d983f434910ad90f93a0813ab86edf555e7a))
* prevent abuse of redirect behavior ([eba3b7b](https://github.com/DIRACGrid/diracx-web/commit/eba3b7bc4f9d394074215986e6d3c15b546b25d5))

## [0.1.0-a7](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a6...v0.1.0-a7) (2025-07-16)


### Features

* new Search Bar for the Job Monitor ([4bbc9a9](https://github.com/DIRACGrid/diracx-web/commit/4bbc9a97c8bb4dd324e550847813ec4789599423))
* new Search Bar for the Job Monitor ([8c759ae](https://github.com/DIRACGrid/diracx-web/commit/8c759ae3ec4ac9dca44b0ca74739e1b6df2ec5b2))
* save and load from the local storage ([725a952](https://github.com/DIRACGrid/diracx-web/commit/725a9527240030a6c39bc5f853e64a5b97720860))
* save and load in/from local storage ([2688537](https://github.com/DIRACGrid/diracx-web/commit/2688537d05b01d45fbe858315ac4d0fa504471a5))


### Bug Fixes

* fix the tests of gubbins ([f6dfa3f](https://github.com/DIRACGrid/diracx-web/commit/f6dfa3f76a1d018b17a05294924024583f84b7ec))
* gubbins tests ([e4e2b00](https://github.com/DIRACGrid/diracx-web/commit/e4e2b005c131c14b570a5f7fea3332cbb19a6041))
* owner monitor ([c93d4cf](https://github.com/DIRACGrid/diracx-web/commit/c93d4cf8e9cc914bb06c4c16b35d2748861b6f5b))
* remove the second definition of the application provider ([818adc6](https://github.com/DIRACGrid/diracx-web/commit/818adc6e9e15127f6dd694f13db6334301731db5))

## [0.1.0-a6](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a5...v0.1.0-a6) (2025-05-28)


### Features

* add share and import features ([51d243c](https://github.com/DIRACGrid/diracx-web/commit/51d243c5e866e0e245e2a0f502100eea05df9284))
* add share and import features ([a909cde](https://github.com/DIRACGrid/diracx-web/commit/a909cded56ab32cb332c7afab8ef258b1d65add5))
* handle outdated imported states with automatic structure update ([b0ba08c](https://github.com/DIRACGrid/diracx-web/commit/b0ba08cc8a1a7e76ceb520c391983cccd155b1ca))
* handle outdated imported states with automatic structure update ([c4bf803](https://github.com/DIRACGrid/diracx-web/commit/c4bf803681207052fff81d0663ee0b53835d93dd))
* move FilterToolbar from DataTable to JobMonitor + remove filters from URL ([9d208cd](https://github.com/DIRACGrid/diracx-web/commit/9d208cde8d33b0e7b3f8ea055c3ce2aa2930204d))
* point to the new documentation and make it flexible ([aa12598](https://github.com/DIRACGrid/diracx-web/commit/aa12598d54cbd4388dd3bc34cf7c6c2885caa0bf))
* point to the new documentation and make it flexible ([46de738](https://github.com/DIRACGrid/diracx-web/commit/46de73897d9113f46c18d9f51973783cef03b2bb))
* the JobHistoryDialog component relies on Stepper instead of Table ([bfed3b8](https://github.com/DIRACGrid/diracx-web/commit/bfed3b8e4720cb591265775d85b16b6494d0461d))
* use FilterToolbar from JobMonitor instead of from DataTable ([2e9618e](https://github.com/DIRACGrid/diracx-web/commit/2e9618e485077edfc5b0a39dc2d5e0867e93940e))


### Bug Fixes

* oidc issue forcing users to remove session storage ([5b75aa4](https://github.com/DIRACGrid/diracx-web/commit/5b75aa43af9423feea3c8582aba382e6d0730b16))
* oidc issue forcing users to remove session storage ([2125136](https://github.com/DIRACGrid/diracx-web/commit/2125136f0e380dcc3edf0132c16bb42f5242c16a))
* remove the dashboard from the url and remove the BaseApp ([e429b91](https://github.com/DIRACGrid/diracx-web/commit/e429b911fd74233c156ea9fc51daa0b5bbadb2c7))
* remove the dashboard from the url and remove the BaseApp ([49fc56c](https://github.com/DIRACGrid/diracx-web/commit/49fc56c41abd51ad81710084dc7fad7f3765477a))
* review suggestions ([2116630](https://github.com/DIRACGrid/diracx-web/commit/211663064539cc5311393a68f796c70a977713d5))
* review suggestions ([502f543](https://github.com/DIRACGrid/diracx-web/commit/502f543bc626d8a26fd702d1504ebcf289df00b1))

## [0.1.0-a5](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a4...v0.1.0-a5) (2025-05-09)


### Features

* better cache the intermediate layers in the docker build stage ([f2f2a55](https://github.com/DIRACGrid/diracx-web/commit/f2f2a5598c2a1cf1ed986f1e26a6b51e0837ec7a))
* change tables into zebra tables ([764b2b0](https://github.com/DIRACGrid/diracx-web/commit/764b2b055bf45004ca52e5765be35ebc64a1ae0c))
* create the  error component ([d3a3235](https://github.com/DIRACGrid/diracx-web/commit/d3a32355989eed0a104a9d2435f89b682b9cc686))
* new rules in lint config and fix ([d22f74d](https://github.com/DIRACGrid/diracx-web/commit/d22f74d70f4f58284f176637d3c740511b2512fb))


### Bug Fixes

* change for tests ([f2458cc](https://github.com/DIRACGrid/diracx-web/commit/f2458cc304cebae27999955ae6e192d2d8025efa))

## [0.1.0-a4](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a3...v0.1.0-a4) (2025-04-02)


### Features

* enable remote backend connection ([e842821](https://github.com/DIRACGrid/diracx-web/commit/e842821260917a88fd569679cd578179d65794e3))
* enable remote backend connection ([c083d9a](https://github.com/DIRACGrid/diracx-web/commit/c083d9aeca398295860f9212b0401fbe73172ae2))


### Bug Fixes

* **docs:** remove old diagram ([99f979f](https://github.com/DIRACGrid/diracx-web/commit/99f979fa77f3fb87171bda0a73c243395e4ec860))
* **docs:** remove old diagram ([1f5abff](https://github.com/DIRACGrid/diracx-web/commit/1f5abff007381018682092c080e37b04f9d5d7ce))
* **github action:** npm publish ([2caa7cf](https://github.com/DIRACGrid/diracx-web/commit/2caa7cf65f6f6940e067fb50292e1d647f65e5c5))
* **github action:** npm publish ([df160c2](https://github.com/DIRACGrid/diracx-web/commit/df160c2d662deeddf312a227c0acc581af8f69ba))

## [0.1.0-a3](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a2...v0.1.0-a3) (2024-12-20)


### Features

* better filter ux ([e9c1599](https://github.com/DIRACGrid/diracx-web/commit/e9c1599511aa492b11afd7fa887180272d548598))
* **CI:** add extension tests within the CI ([b51fb3a](https://github.com/DIRACGrid/diracx-web/commit/b51fb3a403fa451f85a271cb23baaa69f16bb0eb))
* **datatable:** adapt input fields for filter values ([7b14979](https://github.com/DIRACGrid/diracx-web/commit/7b149798a68beff9873f4961ec1cbdc35e4bf21d))
* **DataTable:** resize, hide/show columns and more features... ([594b21a](https://github.com/DIRACGrid/diracx-web/commit/594b21ab92f3f859789c583b4442f9ce4c2bd325))
* **dependencies:** upgrade to eslint9 (nextjs15 and mui6) ([0d456bf](https://github.com/DIRACGrid/diracx-web/commit/0d456bf512dc64e82a4efc66842205fdf04f1711))
* **doc:** add user/dev/admin documentation ([cbaa472](https://github.com/DIRACGrid/diracx-web/commit/cbaa4729fcccdc81f48ca8c57466de559cd88b7f))
* **extension:** add the OwnerMonitor component ([9c9dbe3](https://github.com/DIRACGrid/diracx-web/commit/9c9dbe33789cd3ff7ffdbe984b90c3afff5c5a3d))
* **extension:** use the local diracx-web-components ([dc93692](https://github.com/DIRACGrid/diracx-web/commit/dc936920f9e49a13e02060d796f6ab152be37126))
* **library:** add profile details (username, vo, group, properties) ([53e9574](https://github.com/DIRACGrid/diracx-web/commit/53e9574242339480df9000a0a69c0e0e3ff44ec2))
* **management:** drop lerna and restructure a bit the monorepo ([752af22](https://github.com/DIRACGrid/diracx-web/commit/752af227b2ad0a55208d600c2a7025fff6ed7ade))
* **README:** include a mermaid architecture overview diagram ([8ac1f13](https://github.com/DIRACGrid/diracx-web/commit/8ac1f134e7cc794b7971e8c85d71d1af9ed44b98))
* **style:** make the code more consistent ([f3927ee](https://github.com/DIRACGrid/diracx-web/commit/f3927ee87a100f482e7cf93ce8b82e390c96e7fb))


### Bug Fixes

* **e2e:** adapt cypress tests ([eeceb59](https://github.com/DIRACGrid/diracx-web/commit/eeceb59cd6cee1a772c92fcead48e229f67996c1))
* filters not applied are cleared when changing the sections ([dda6abc](https://github.com/DIRACGrid/diracx-web/commit/dda6abc080d8ed70478165a4565cb7c7ebe8e117))
* **JobDataService:** api breaking changes ([7e91084](https://github.com/DIRACGrid/diracx-web/commit/7e91084d77f1a8f33d6943c431fa23faeb31b3e1))
* **README:** link to gh action workflows ([fa396b7](https://github.com/DIRACGrid/diracx-web/commit/fa396b79c239d44683c8c56de937df73309eb30d))
* **tsc-files:** tsc-files does not recognize chipColor ([48818ff](https://github.com/DIRACGrid/diracx-web/commit/48818ffaf5c689edf4e420820c39cd9a03257038))
* tsup and eslint errors ([32c3a83](https://github.com/DIRACGrid/diracx-web/commit/32c3a8343aef76ab079be9a2f341bc75249ddd32))
* use MUI for personal details ([9a71c8e](https://github.com/DIRACGrid/diracx-web/commit/9a71c8e93543e593d625b715d5a99600ff4235fc))

## [0.1.0-a2](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a1...v0.1.0-a2) (2024-08-26)


### Features

* adapt for github actions ([d29dcd2](https://github.com/DIRACGrid/diracx-web/commit/d29dcd25db8db0772005d73ae70347e6addb4a47))
* adapt release-please config and use npm org scope ([920dad0](https://github.com/DIRACGrid/diracx-web/commit/920dad0e936f748a743c659f83356893ba37fb6c))
* add extension example ([a7317ad](https://github.com/DIRACGrid/diracx-web/commit/a7317add43e773044317abd5a17ae53b78850c1a))
* ease component customization with props ([9c5b05c](https://github.com/DIRACGrid/diracx-web/commit/9c5b05cbea042a0cd66881262a079bf0fe123464))
* group context providers into one ([5f678b9](https://github.com/DIRACGrid/diracx-web/commit/5f678b97c47ff4b4f72729c6bcec83b0b6257eb9))
* lerna monorepo and npm workspaces, component library ([0c37eb2](https://github.com/DIRACGrid/diracx-web/commit/0c37eb20cd3957fcabbf787dcd93be5cf4221f22))
* move jest tests to components library ([5a88a3c](https://github.com/DIRACGrid/diracx-web/commit/5a88a3ce9590b1173c34b043a04a9d403f71ed9d))
* remove NextJs deps & add Navigation Context ([060b57d](https://github.com/DIRACGrid/diracx-web/commit/060b57d86290162f7079271c3ea8f8abdf63d211))
* use npm package in extension example ([2b04926](https://github.com/DIRACGrid/diracx-web/commit/2b04926fb0bbb009c9f5f80a5ec32aed96f19782))


### Bug Fixes

* apply PR suggestions ([573de5e](https://github.com/DIRACGrid/diracx-web/commit/573de5e3278b5561d6b6a3770c51161931ec3320))
* apply PR suggestions ([ac52c81](https://github.com/DIRACGrid/diracx-web/commit/ac52c81d84347b79c5c161d418dc10dcb9d02df7))
* apply PR suggestions ([6b00fc0](https://github.com/DIRACGrid/diracx-web/commit/6b00fc0f375e40a27fce55972bb5efbfea532ab3))
* husky hooks and lint-staged ([e0c72ad](https://github.com/DIRACGrid/diracx-web/commit/e0c72adbc1d523d06c101e9f8818e7bcfc882faa))
* logo are broken in GitHub pages ([09f8fb1](https://github.com/DIRACGrid/diracx-web/commit/09f8fb11f0ad65979940aa5a71d34b3bd41ad7cf))
* **prettier:** changelogs are not ignored by prettier ([1425cae](https://github.com/DIRACGrid/diracx-web/commit/1425caefecfec6c4a76788247e57175a8e5cbc3f))
* **tsup:** remove cjs and es5 ([93f09a1](https://github.com/DIRACGrid/diracx-web/commit/93f09a1023f91239a5e5a8d969ceb5f7b9a6aa54))
* wrong lib exports & add prepack build ([c2478d5](https://github.com/DIRACGrid/diracx-web/commit/c2478d5d1f08bc771b60c01904a505e9f0feaab9))
* wrong lib exports, Dockerfile not in root dir ([67160ae](https://github.com/DIRACGrid/diracx-web/commit/67160ae51908c9bfae2ce953767251a29ba7457e))

## [0.1.0-a1](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a0...v0.1.0-a1) (2024-06-24)


### Features

* a first ugly and not responsive front page ([215ac97](https://github.com/DIRACGrid/diracx-web/commit/215ac97a07bacd718d2c13bcf1787832cbe8fb79))
* add /auth page ([8dc40ed](https://github.com/DIRACGrid/diracx-web/commit/8dc40edbc6603fdc8ec2103411ba6eeff1334b3a))
* add a few comments ([c8b9ca9](https://github.com/DIRACGrid/diracx-web/commit/c8b9ca94c26b63999e1f2cfbd6ce06b554cbdea7))
* add a first test ([28c8ca8](https://github.com/DIRACGrid/diracx-web/commit/28c8ca874b150cf06ee919da55c1f8f7d268f37e))
* add a hooks folder ([1646971](https://github.com/DIRACGrid/diracx-web/commit/1646971a726ff63e59b82e0cfff0e7f160726537))
* add a logout button ([2571fa3](https://github.com/DIRACGrid/diracx-web/commit/2571fa324854d35533e98efc1c447540393f80f2))
* add cypress in the CI ([dd6ebf6](https://github.com/DIRACGrid/diracx-web/commit/dd6ebf664ff90627c7aa8924a9f7ba3a273cf29d))
* add cypress test to login/logout ([86ab6a9](https://github.com/DIRACGrid/diracx-web/commit/86ab6a9895f33f1b1937e1c5f485f42035c3f765))
* add dark mode ([3795724](https://github.com/DIRACGrid/diracx-web/commit/379572497976db92fdc274135b999d244a0db616))
* add Dashboard button from showcase page ([7a4969f](https://github.com/DIRACGrid/diracx-web/commit/7a4969f07bc3630316909ce8c60cec41ed2ec434))
* add dependabot ([bacd0bf](https://github.com/DIRACGrid/diracx-web/commit/bacd0bfad197cc76bb0a5f91b584f03fe4d08276))
* add filters v1 ([abf276d](https://github.com/DIRACGrid/diracx-web/commit/abf276df9d7ddbef59e6fb70750548fc529bcc89))
* add filters v2 ([cea3796](https://github.com/DIRACGrid/diracx-web/commit/cea3796bbb1fb154d29801b3cf8c91e194c850b4))
* add functions Delete, Kill, Remove, Copy to the DataTable ([4b9d3a5](https://github.com/DIRACGrid/diracx-web/commit/4b9d3a5b03adc483152fe474a94647f5c6063347))
* add job history ([16b5c4d](https://github.com/DIRACGrid/diracx-web/commit/16b5c4d28d1007cc084add0087629f3b92785448))
* add more responsiveness ([873d1b9](https://github.com/DIRACGrid/diracx-web/commit/873d1b9883ec5d4e9589efbafa4c55477bbbbfdc))
* add more tests ([257d000](https://github.com/DIRACGrid/diracx-web/commit/257d0002111c531fdfb8baed2c2f88da32d3413c))
* add react beautiful dnd lib ([67dc88b](https://github.com/DIRACGrid/diracx-web/commit/67dc88be1320bd32dee08ad87ede24cb577e0860))
* add run_demo ([4e5f337](https://github.com/DIRACGrid/diracx-web/commit/4e5f33790715ffb93936b8e421ec823e831b1983))
* add shortcuts to filters ([11aff2c](https://github.com/DIRACGrid/diracx-web/commit/11aff2ca769ff77f5ec0a75a9ec894764ebdb162))
* add test section in the README ([443bc29](https://github.com/DIRACGrid/diracx-web/commit/443bc291242386b2aabcd32bf599b1163118787e))
* adding the structure and a job monitoring page (draft) ([35be213](https://github.com/DIRACGrid/diracx-web/commit/35be2133633e51221181a182db55bbacd7cf6962))
* App title in the header and current app selected in the Drawer ([7733bfb](https://github.com/DIRACGrid/diracx-web/commit/7733bfb248e3596d7822ad0fca289ae92d36ac40))
* Application Provider & Section in URL ([203f2eb](https://github.com/DIRACGrid/diracx-web/commit/203f2eb5e40778724a0f1d1c1fb67b97a1e922a0))
* change pages structure to avoid dashboard menu refresh ([e80c73f](https://github.com/DIRACGrid/diracx-web/commit/e80c73f8022506acaf6520ba999b3d16726c4dcb))
* code quality tool and login button ([aef2468](https://github.com/DIRACGrid/diracx-web/commit/aef246878d243b6f109cf5a4096af9ff53843dbd))
* config eslint import plugin ([c46999a](https://github.com/DIRACGrid/diracx-web/commit/c46999a9dd23217b574fce7e2ea942069829ae00))
* containerise the project ([4f52eb7](https://github.com/DIRACGrid/diracx-web/commit/4f52eb7abce80a8e3b338227aedd37cec21913b6))
* create sub-directories in components ([0cc756f](https://github.com/DIRACGrid/diracx-web/commit/0cc756f84760a7f17ef83118d633ec281f5e8c99))
* **datatable:** integrate virtuoso for better performances ([246ff6a](https://github.com/DIRACGrid/diracx-web/commit/246ff6a764bae83adea88812da2c86825d8f8b06))
* draggable dashboard menu ([6c03fee](https://github.com/DIRACGrid/diracx-web/commit/6c03fee150c68af3c207f6d1702d9ebd6d4f17ad))
* dynamically change the OIDCProvider configuration ([eecdfb2](https://github.com/DIRACGrid/diracx-web/commit/eecdfb2938f2bf4bb54a99dfd0919f3326853d0a))
* env variables and default oidc config for diracx ([3cadce3](https://github.com/DIRACGrid/diracx-web/commit/3cadce3fea8acf7fde1016e998abef2f8e850719))
* **gha:** improve github workflows ([fd35826](https://github.com/DIRACGrid/diracx-web/commit/fd35826646bbfd68f636d57cad0bf82f2ba9de23))
* github discussion templates ([1398032](https://github.com/DIRACGrid/diracx-web/commit/1398032ccbf74f4293e49ba8e769e20206471a37))
* improve transition states and errors ([6efbb83](https://github.com/DIRACGrid/diracx-web/commit/6efbb8371337cc3480fd5a9c8610e90af5d34013))
* integrate first GA workflow ([f09ca80](https://github.com/DIRACGrid/diracx-web/commit/f09ca809b17aeb3ac95a020f7314893dffd78cf1))
* **jobs:** link pagination to the API ([844b745](https://github.com/DIRACGrid/diracx-web/commit/844b7459460a9f4f7801b4c8978aff35b5a2fda4))
* **jobs:** sort is performed in the backend ([0177655](https://github.com/DIRACGrid/diracx-web/commit/01776559c25ec1b96b82941397de4d86d89f52ec))
* Lint imports problems as errors and fix them ([547c7d1](https://github.com/DIRACGrid/diracx-web/commit/547c7d1d744d48b869c1f7f98de28e932752f204))
* Migrating to pragmatic dnd - implementation ([519c7c5](https://github.com/DIRACGrid/diracx-web/commit/519c7c58a871c8314d179711dfceffd710abe131))
* Migrating to pragmatic dnd - removing react beautiful dnd ([c0b8886](https://github.com/DIRACGrid/diracx-web/commit/c0b8886dedd88839cd805e040ce1f9065117b6cd))
* move components folder from /src/app to /src ([990e281](https://github.com/DIRACGrid/diracx-web/commit/990e2816a015aa0d1ebadc9b0466daef7f6ba02f))
* oidc library ([a540631](https://github.com/DIRACGrid/diracx-web/commit/a5406311266af15e0e4a16c16b94173be7ee8784))
* **README:** edit readme ([db37351](https://github.com/DIRACGrid/diracx-web/commit/db373515da7bbd2193680addc7a0814b5a06590e))
* remove emotion and x-data-grid from package.json ([c66e05b](https://github.com/DIRACGrid/diracx-web/commit/c66e05b73a66a5f2ecf66ad3a7dacda97cf6e384))
* replace mui-x-data-grid with mui-core table ([20bfa45](https://github.com/DIRACGrid/diracx-web/commit/20bfa4561c37e1d67477d8554c658411cdf3db69))
* save/restore filters in URL ([6972417](https://github.com/DIRACGrid/diracx-web/commit/6972417b3c109a37c6908dfdab4a36c7f9c5c125))
* setup prettier correctly with default options ([9041ccf](https://github.com/DIRACGrid/diracx-web/commit/9041ccf4fb96a4671f06d8854cdb8ff9e7bd6bb1))
* shorten URL with jsonCrush lib ([43376a4](https://github.com/DIRACGrid/diracx-web/commit/43376a4ff1f64737c6e11aff2a144d4131b60b50))
* split DashboardAppBar into Dashboard and DashboardDrawer ([87f69ad](https://github.com/DIRACGrid/diracx-web/commit/87f69ad9cc3c78d8e53a732542231319ebcbd988))
* split DataTable in several modules + tests ([bd4e332](https://github.com/DIRACGrid/diracx-web/commit/bd4e332aa719c37c96d2b8ee38d5dd755d651c18))
* Store filters in dashboard + auth redirection + scrollbar style ([f3b1c89](https://github.com/DIRACGrid/diracx-web/commit/f3b1c89f270a5d8158f9f11762b3c623d84793ef))
* test loginForm ([b9ce6ae](https://github.com/DIRACGrid/diracx-web/commit/b9ce6ae43b8766df6b5ad3fa430e303392f56864))
* tests ([e180b96](https://github.com/DIRACGrid/diracx-web/commit/e180b96f8b1a232a6cd732e789ea7e92595fdc9d))
* useState for Groups ([cdb036d](https://github.com/DIRACGrid/diracx-web/commit/cdb036da31e17b74c5f21151ddf93504dd51608f))
* Working Dashboard menu ([1d6deff](https://github.com/DIRACGrid/diracx-web/commit/1d6deff1cde4270a630ec713fe0b742e40136675))


### Bug Fixes

* adapt CI to diracx-charts changes ([e5331a9](https://github.com/DIRACGrid/diracx-web/commit/e5331a96ffebee7653844a0841ece325ed10fade))
* app creation not updating sections correctly ([dc7982b](https://github.com/DIRACGrid/diracx-web/commit/dc7982b21f98da2eac676db10e7ce817fda9d991))
* CI containerised ([82bbe44](https://github.com/DIRACGrid/diracx-web/commit/82bbe4449bfebdd384b424989a54a670ce872700))
* DataTable with fixed size ([2ce94a4](https://github.com/DIRACGrid/diracx-web/commit/2ce94a442612e5e6d9178563479c1ddd307cfdad))
* diracx url ([4f5a67a](https://github.com/DIRACGrid/diracx-web/commit/4f5a67af848149eb549d7a1e7583e2254c01fe73))
* dragging preview bug ([b123fc0](https://github.com/DIRACGrid/diracx-web/commit/b123fc0ed4d58e5ac5776da4176a8ce40c33bcd1))
* ga remove the build step as not necessary now ([63922ec](https://github.com/DIRACGrid/diracx-web/commit/63922ecf36c62aa829757971b1ac85cdd481e1a2))
* **gha:** workflows and dependabot ([81df43b](https://github.com/DIRACGrid/diracx-web/commit/81df43b3e63389e1edaba596e1aebca6d07ff65c))
* **gha:** workflows and release-please ([787c1d4](https://github.com/DIRACGrid/diracx-web/commit/787c1d4f7033a48fa24ea97eeb96e240bcd7442a))
* handle the case where no job is available ([6702591](https://github.com/DIRACGrid/diracx-web/commit/6702591baabd340d4a231fbd8b7effa5009f9fae))
* jobmonitor filter urls ([9f5edbd](https://github.com/DIRACGrid/diracx-web/commit/9f5edbdfcaa59791225ff25a69155ac637709d6a))
* mui update ([44cbbe7](https://github.com/DIRACGrid/diracx-web/commit/44cbbe7b8220769e6c0a468237aa91d14413d601))
* nginx does not handle pages with no subdirectory ([a02c1a1](https://github.com/DIRACGrid/diracx-web/commit/a02c1a19a80d70278bf1e7f8d6493c47f19d63d3))
* **prettier:** applicationDialog ([cd9f251](https://github.com/DIRACGrid/diracx-web/commit/cd9f251642f843c3ad3a117cc12ab16f950041d5))
* replace age with technical proficiency ([e987e5b](https://github.com/DIRACGrid/diracx-web/commit/e987e5b9c7c03068f0cb7374201d2b76c7066648))
* Resolve issues highlighted in PR review ([fc9301f](https://github.com/DIRACGrid/diracx-web/commit/fc9301fda2d3656254f9078db4ecb426e0f9c461))
* simplify multi-vo login a bit ([864404b](https://github.com/DIRACGrid/diracx-web/commit/864404bf7a18df6bdab30c942908e9c0883c342d))
* simplify the WebApp survey ([91bb1e7](https://github.com/DIRACGrid/diracx-web/commit/91bb1e78b9beab07e7c6f127fd9d9fefd3db705e))
* tests ([141c59b](https://github.com/DIRACGrid/diracx-web/commit/141c59bcad56accdc718c9ae0dc5a2aa50705492))
* theme persistence ([0b5dd67](https://github.com/DIRACGrid/diracx-web/commit/0b5dd67a81139c2b276d39d64b376355fb37dd88))
* **unit-tests:** metadata and job data table ([5791c5e](https://github.com/DIRACGrid/diracx-web/commit/5791c5e1433d1b53f6e1692fe3773860f241479a))
* update node image ([69320e6](https://github.com/DIRACGrid/diracx-web/commit/69320e649f732f73ab5d55d0f5c84fdd948117ce))
* warning about component update ([ef26658](https://github.com/DIRACGrid/diracx-web/commit/ef26658facac4f2f93eab55d916eca3445c0cf9b))
* warnings in the CI ([ddfbb2d](https://github.com/DIRACGrid/diracx-web/commit/ddfbb2dc2774409121d0c3bc3ff732fcbff314d3))
* white button on white background ([e640b9d](https://github.com/DIRACGrid/diracx-web/commit/e640b9dfc28a25672bd07658e7976c214bc0553e))
