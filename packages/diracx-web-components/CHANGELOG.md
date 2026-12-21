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
* **deps:** update node.js to v26 ([4ff0bad](https://github.com/DIRACGrid/diracx-web/commit/4ff0bad1627cd8edfaadc578206c030e40479036))
* **deps:** update node.js to v26 ([fc574f4](https://github.com/DIRACGrid/diracx-web/commit/fc574f4983ed22a45e1fdf34411a92cf6b64baed))

## [0.1.0-a12](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a11...v0.1.0-a12) (2026-11-24)


### ⚠ BREAKING CHANGES

* **jobmonitor:** the tuple-based fetcher export is gone from @dirac-grid/diracx-web-components/hooks; use the object-based fetcher from @dirac-grid/diracx-web-components/services instead. Operators.EGUALS is renamed Operators.EQUALS, and the DataTable API changed with the module split.
* **packaging:** react, react-dom, @mui/material, @mui/icons-material, @emotion/react, @emotion/styled, @axa-fr/react-oidc and swr are now peerDependencies and must be installed by the consuming application. Deep imports that relied on the removed per-directory package.json stubs must use the documented subpath exports instead.

### Bug Fixes

* default documentation URL to diracx.diracgrid.org ([b3eac9c](https://github.com/DIRACGrid/diracx-web/commit/b3eac9c1f347ad44dc6317ff0ad35e9c8a287b52))
* default documentation URL to diracx.diracgrid.org ([13bf04f](https://github.com/DIRACGrid/diracx-web/commit/13bf04f6a546ff5aafc6e86096513bee4577d148))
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
* **deps:** update dependency @atlaskit/pragmatic-drag-and-drop-react-drop-indicator to v3 ([876a3c5](https://github.com/DIRACGrid/diracx-web/commit/876a3c51f450e3af70edacc25515d5fe208eb100))
* **deps:** update dependency @types/node to v24 ([055109d](https://github.com/DIRACGrid/diracx-web/commit/055109d279fa0b51b4e930148fcd525a6d8ff77b))
* **deps:** update material-ui monorepo ([6b12dca](https://github.com/DIRACGrid/diracx-web/commit/6b12dca8775c68c2e0743abbaf772fd6883b5cc2))
* **deps:** update npm dependencies (non-major) ([c7dec96](https://github.com/DIRACGrid/diracx-web/commit/c7dec965a18b56d534eefa4d64baa4bb08c953fe))
* **deps:** update react monorepo ([cb03f7f](https://github.com/DIRACGrid/diracx-web/commit/cb03f7f5204d92af7267b3b63ef4fa33ad805d48))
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

* gubbins tests ([e4e2b00](https://github.com/DIRACGrid/diracx-web/commit/e4e2b005c131c14b570a5f7fea3332cbb19a6041))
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

* change tables into zebra tables ([764b2b0](https://github.com/DIRACGrid/diracx-web/commit/764b2b055bf45004ca52e5765be35ebc64a1ae0c))
* create the  error component ([d3a3235](https://github.com/DIRACGrid/diracx-web/commit/d3a32355989eed0a104a9d2435f89b682b9cc686))


### Bug Fixes

* change for tests ([f2458cc](https://github.com/DIRACGrid/diracx-web/commit/f2458cc304cebae27999955ae6e192d2d8025efa))

## [0.1.0-a4](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a3...v0.1.0-a4) (2025-04-02)


### Features

* enable remote backend connection ([e842821](https://github.com/DIRACGrid/diracx-web/commit/e842821260917a88fd569679cd578179d65794e3))
* enable remote backend connection ([c083d9a](https://github.com/DIRACGrid/diracx-web/commit/c083d9aeca398295860f9212b0401fbe73172ae2))

## [0.1.0-a3](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a2...v0.1.0-a3) (2024-12-20)


### Features

* better filter ux ([e9c1599](https://github.com/DIRACGrid/diracx-web/commit/e9c1599511aa492b11afd7fa887180272d548598))
* **CI:** add extension tests within the CI ([b51fb3a](https://github.com/DIRACGrid/diracx-web/commit/b51fb3a403fa451f85a271cb23baaa69f16bb0eb))
* **datatable:** adapt input fields for filter values ([7b14979](https://github.com/DIRACGrid/diracx-web/commit/7b149798a68beff9873f4961ec1cbdc35e4bf21d))
* **DataTable:** resize, hide/show columns and more features... ([594b21a](https://github.com/DIRACGrid/diracx-web/commit/594b21ab92f3f859789c583b4442f9ce4c2bd325))
* **dependencies:** upgrade to eslint9 (nextjs15 and mui6) ([0d456bf](https://github.com/DIRACGrid/diracx-web/commit/0d456bf512dc64e82a4efc66842205fdf04f1711))
* **doc:** add user/dev/admin documentation ([cbaa472](https://github.com/DIRACGrid/diracx-web/commit/cbaa4729fcccdc81f48ca8c57466de559cd88b7f))
* **extension:** use the local diracx-web-components ([dc93692](https://github.com/DIRACGrid/diracx-web/commit/dc936920f9e49a13e02060d796f6ab152be37126))
* **library:** add profile details (username, vo, group, properties) ([53e9574](https://github.com/DIRACGrid/diracx-web/commit/53e9574242339480df9000a0a69c0e0e3ff44ec2))
* **management:** drop lerna and restructure a bit the monorepo ([752af22](https://github.com/DIRACGrid/diracx-web/commit/752af227b2ad0a55208d600c2a7025fff6ed7ade))
* **style:** make the code more consistent ([f3927ee](https://github.com/DIRACGrid/diracx-web/commit/f3927ee87a100f482e7cf93ce8b82e390c96e7fb))


### Bug Fixes

* **e2e:** adapt cypress tests ([eeceb59](https://github.com/DIRACGrid/diracx-web/commit/eeceb59cd6cee1a772c92fcead48e229f67996c1))
* filters not applied are cleared when changing the sections ([dda6abc](https://github.com/DIRACGrid/diracx-web/commit/dda6abc080d8ed70478165a4565cb7c7ebe8e117))
* **JobDataService:** api breaking changes ([7e91084](https://github.com/DIRACGrid/diracx-web/commit/7e91084d77f1a8f33d6943c431fa23faeb31b3e1))
* **tsc-files:** tsc-files does not recognize chipColor ([48818ff](https://github.com/DIRACGrid/diracx-web/commit/48818ffaf5c689edf4e420820c39cd9a03257038))
* tsup and eslint errors ([32c3a83](https://github.com/DIRACGrid/diracx-web/commit/32c3a8343aef76ab079be9a2f341bc75249ddd32))
* use MUI for personal details ([9a71c8e](https://github.com/DIRACGrid/diracx-web/commit/9a71c8e93543e593d625b715d5a99600ff4235fc))

## [0.1.0-a2](https://github.com/DIRACGrid/diracx-web/compare/v0.1.0-a1...v0.1.0-a2) (2024-08-26)


### Features

* adapt for github actions ([d29dcd2](https://github.com/DIRACGrid/diracx-web/commit/d29dcd25db8db0772005d73ae70347e6addb4a47))
* adapt release-please config and use npm org scope ([920dad0](https://github.com/DIRACGrid/diracx-web/commit/920dad0e936f748a743c659f83356893ba37fb6c))
* ease component customization with props ([9c5b05c](https://github.com/DIRACGrid/diracx-web/commit/9c5b05cbea042a0cd66881262a079bf0fe123464))
* group context providers into one ([5f678b9](https://github.com/DIRACGrid/diracx-web/commit/5f678b97c47ff4b4f72729c6bcec83b0b6257eb9))
* lerna monorepo and npm workspaces, component library ([0c37eb2](https://github.com/DIRACGrid/diracx-web/commit/0c37eb20cd3957fcabbf787dcd93be5cf4221f22))
* move jest tests to components library ([5a88a3c](https://github.com/DIRACGrid/diracx-web/commit/5a88a3ce9590b1173c34b043a04a9d403f71ed9d))
* remove NextJs deps & add Navigation Context ([060b57d](https://github.com/DIRACGrid/diracx-web/commit/060b57d86290162f7079271c3ea8f8abdf63d211))


### Bug Fixes

* apply PR suggestions ([573de5e](https://github.com/DIRACGrid/diracx-web/commit/573de5e3278b5561d6b6a3770c51161931ec3320))
* apply PR suggestions ([ac52c81](https://github.com/DIRACGrid/diracx-web/commit/ac52c81d84347b79c5c161d418dc10dcb9d02df7))
* husky hooks and lint-staged ([e0c72ad](https://github.com/DIRACGrid/diracx-web/commit/e0c72adbc1d523d06c101e9f8818e7bcfc882faa))
* logo are broken in GitHub pages ([09f8fb1](https://github.com/DIRACGrid/diracx-web/commit/09f8fb11f0ad65979940aa5a71d34b3bd41ad7cf))
* **prettier:** changelogs are not ignored by prettier ([1425cae](https://github.com/DIRACGrid/diracx-web/commit/1425caefecfec6c4a76788247e57175a8e5cbc3f))
* **tsup:** remove cjs and es5 ([93f09a1](https://github.com/DIRACGrid/diracx-web/commit/93f09a1023f91239a5e5a8d969ceb5f7b9a6aa54))
* wrong lib exports & add prepack build ([c2478d5](https://github.com/DIRACGrid/diracx-web/commit/c2478d5d1f08bc771b60c01904a505e9f0feaab9))
* wrong lib exports, Dockerfile not in root dir ([67160ae](https://github.com/DIRACGrid/diracx-web/commit/67160ae51908c9bfae2ce953767251a29ba7457e))
