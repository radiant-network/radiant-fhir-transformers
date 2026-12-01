# Radiant FHIR Resource Transformers Change History

## Release 3.0.0

### Summary

- Emojis: ? x2
- Categories: Other Changes x2

### New features and changes

- [#142](https://github.com/radiant-network/radiant-fhir-transformers/pull/142) -  :arrow_up: Update sqlonfhir dependency to radiant-newtork/sqlonfhir - [fbefc48e](https://github.com/radiant-network/radiant-fhir-transformers/commit/fbefc48ecb6b861319d403775b34de6ca385b2ad) by [haynescd](https://github.com/haynescd)
- [#141](https://github.com/radiant-network/radiant-fhir-transformers/pull/141) -  Update transformer to have optional config - [bb4ba280](https://github.com/radiant-network/radiant-fhir-transformers/commit/bb4ba280631555bfedc4890adc1a8726c9936bd9) by [haynescd](https://github.com/haynescd)


## Release 2.2.1

### Summary

- Emojis: 🛠️ x1, ? x1, ✨ x1
- Categories: Additions x1, Other Changes x2

### New features and changes

- [#133](https://github.com/radiant-network/radiant-fhir-transformers/pull/133) - 🛠️ update gh actions, add uv ruff and pyrefly - [11cf0cf6](https://github.com/radiant-network/radiant-fhir-transformers/commit/11cf0cf6c1cbb1a86d5d1a4ecca4182076fa3e02) by [shanewilson](https://github.com/shanewilson)
- [#138](https://github.com/radiant-network/radiant-fhir-transformers/pull/138) -  Optional click dep - [ce56689e](https://github.com/radiant-network/radiant-fhir-transformers/commit/ce56689ee6ec10db6ba6b9cd06c6544f6e7f6548) by [haynescd](https://github.com/haynescd)
- [#131](https://github.com/radiant-network/radiant-fhir-transformers/pull/131) - ✨ [PLAT-1137] Add Data Absent Reason Extension Extraction for Procedure - [8b8580f7](https://github.com/radiant-network/radiant-fhir-transformers/commit/8b8580f778cd92c4917c9ff9da110cd85cb1f4ec) by [liberaliscomputing](https://github.com/liberaliscomputing)


## Release 2.2.0

### Summary

- Emojis: ? x2, 🚀 x1, ✨ x2
- Categories: Additions x2, Ops x1, Other Changes x2

### New features and changes

- [#129](https://github.com/radiant-network/radiant-fhir-transformers/pull/129) -  :bug: Remove Id when calculating the Hash - [d11355ea](https://github.com/radiant-network/radiant-fhir-transformers/commit/d11355eafc2f1aff794e273d6b4aa5e0506f7b97) by [haynescd](https://github.com/haynescd)
- [#128](https://github.com/radiant-network/radiant-fhir-transformers/pull/128) - 🚀 Apply Controlled Nested Handling Pattern to All FHIR View Definitions - [a8d7ca07](https://github.com/radiant-network/radiant-fhir-transformers/commit/a8d7ca07e501aa13e51a9b0368972e9a44640745) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#127](https://github.com/radiant-network/radiant-fhir-transformers/pull/127) - ✨ Apply Controlled Nested Handling Pattern to Observation View Definitions - [86a8e23b](https://github.com/radiant-network/radiant-fhir-transformers/commit/86a8e23b43c1996fb31726bc3aa1920a406f0d8f) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#126](https://github.com/radiant-network/radiant-fhir-transformers/pull/126) -  Add last processed update - [24a89cc2](https://github.com/radiant-network/radiant-fhir-transformers/commit/24a89cc2ef4d6f654d2cdea9298fa53f4d8bc12e) by [haynescd](https://github.com/haynescd)
- [#122](https://github.com/radiant-network/radiant-fhir-transformers/pull/122) - ✨ [PLAT-1057] Enhance MedicationRequest View Definitions with Controlled Nested Structure Handling - [b01b9f7d](https://github.com/radiant-network/radiant-fhir-transformers/commit/b01b9f7d7180ea79f92a1b392fd6fb0dfc62c229) by [liberaliscomputing](https://github.com/liberaliscomputing)


## Release 2.1.0

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#123](https://github.com/radiant-network/radiant-fhir-transformers/pull/123) -  Normalize data when datatypes are list or obj for pyarrow - [3d004628](https://github.com/radiant-network/radiant-fhir-transformers/commit/3d0046282b1093122fa6af85e36ca16346e37c11) by [haynescd](https://github.com/haynescd)


## Release 2.0.0

### Summary

- Emojis: ? x2
- Categories: Other Changes x2

### New features and changes

- [#120](https://github.com/radiant-network/radiant-fhir-transformers/pull/120) -  :truck: Rename subtype to component - [c954735d](https://github.com/radiant-network/radiant-fhir-transformers/commit/c954735d2428c118c2117c1ab3126ef432b30e60) by [znatty22](https://github.com/znatty22)

## Release 1.9.0

### Summary

- Emojis: ? x2
- Categories: Other Changes x2

### New features and changes

- [#116](https://github.com/radiant-network/radiant-fhir-transformers/pull/116) -  :rotating_light: Format files for new line length - [28a833fb](https://github.com/radiant-network/radiant-fhir-transformers/commit/28a833fb6af1cefe79cd22fb4dfb35c0bd6ae2b3) by [haynescd](https://github.com/haynescd)
- [#115](https://github.com/radiant-network/radiant-fhir-transformers/pull/115) -  :bug: Handle JSON serialization (unknown types) like decimal and force json field to be serialized - [47e0642d](https://github.com/radiant-network/radiant-fhir-transformers/commit/47e0642d3ffebd7afe3d2ffcf22cbb2091243615) by [haynescd](https://github.com/haynescd)


## Release 1.8.1

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#113](https://github.com/radiant-network/radiant-fhir-transformers/pull/113) -  :sparkles: Add status col to fhir_resources table - [f322e340](https://github.com/radiant-network/radiant-fhir-transformers/commit/f322e340f6219e2c79d07059cac74606340b2a35) by [znatty22](https://github.com/znatty22)


## Release 1.8.0

### Summary

- Emojis: ✨ x2, ? x1
- Categories: Additions x2, Other Changes x1

### New features and changes

- [#111](https://github.com/radiant-network/radiant-fhir-transformers/pull/111) - ✨ Add and populate new columns in raw_fhir table - [9aed62b2](https://github.com/radiant-network/radiant-fhir-transformers/commit/9aed62b2489596d158aa36dd34805ba67bbbf4c6) by [znatty22](https://github.com/znatty22)
- [#110](https://github.com/radiant-network/radiant-fhir-transformers/pull/110) -  :bug: Fix patient_contact transformer - [dc6d25c1](https://github.com/radiant-network/radiant-fhir-transformers/commit/dc6d25c10ec2511fd0628cd0c0c3d040e0ef336a) by [znatty22](https://github.com/znatty22)
- [#90](https://github.com/radiant-network/radiant-fhir-transformers/pull/90) - ✨ Add MedicationDispense Transformers - [76fb5ef5](https://github.com/radiant-network/radiant-fhir-transformers/commit/76fb5ef5189e6ec398559893ee0f89d6149f31ce) by [awarkow](https://github.com/awarkow)


## Release 1.7.0

### Summary

- Emojis: ♻️ x1
- Categories: Additions x1

### New features and changes

- [#99](https://github.com/radiant-network/radiant-fhir-transformers/pull/99) - ♻️ Modify ViewDefs to eliminate most lists - [de2b39c3](https://github.com/radiant-network/radiant-fhir-transformers/commit/de2b39c35082062c18cda3c9b8363c9d1dd54b73) by [znatty22](https://github.com/znatty22)


## Release 1.6.0

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#107](https://github.com/radiant-network/radiant-fhir-transformers/pull/107) -  :bug: Fix ServiceRequest reason_code transformer - [d833a356](https://github.com/radiant-network/radiant-fhir-transformers/commit/d833a3566a8aafd32e3ea9448f9c1f2740ae5e53) by [znatty22](https://github.com/znatty22)


## Release 1.5.0

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#105](https://github.com/radiant-network/radiant-fhir-transformers/pull/105) -  :bug: Use bulk transform for raw_fhir transformer - [2aa17c8d](https://github.com/radiant-network/radiant-fhir-transformers/commit/2aa17c8d65f4f9c14a4b84ca09aa72d53449e7e7) by [znatty22](https://github.com/znatty22)


## Release 1.4.0

### Summary

- Emojis: ? x1, 🐛 x1
- Categories: Fixes x1, Other Changes x1

### New features and changes

- [#103](https://github.com/radiant-network/radiant-fhir-transformers/pull/103) -  :sparkles: Transform resources in bulk - [88a654b7](https://github.com/radiant-network/radiant-fhir-transformers/commit/88a654b7a0d881577c130dbf47a5f3f1870a8f7c) by [znatty22](https://github.com/znatty22)
- [#102](https://github.com/radiant-network/radiant-fhir-transformers/pull/102) - 🐛 Fix more View Definitions - [77ef90e9](https://github.com/radiant-network/radiant-fhir-transformers/commit/77ef90e9ea079a0e27fcd92b8d7022cbb2a71f97) by [znatty22](https://github.com/znatty22)


## Release 1.3.0

### Summary

- Emojis: 🐛 x1
- Categories: Fixes x1

### New features and changes

- [#100](https://github.com/radiant-network/radiant-fhir-transformers/pull/100) - 🐛 Fix transformer bugs - [ab5fe0fd](https://github.com/radiant-network/radiant-fhir-transformers/commit/ab5fe0fdc95206132d3321f2e25d6e3c4bdb0f45) by [znatty22](https://github.com/znatty22)


## Release 1.2.0

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#97](https://github.com/radiant-network/radiant-fhir-transformers/pull/97) -  :bug: Fix Raw Transformer to allow multiple resourceTypes - [2b530168](https://github.com/radiant-network/radiant-fhir-transformers/commit/2b530168566f412660798f5b43da01e463baecff) by [haynescd](https://github.com/haynescd)


## Release 1.1.0

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#95](https://github.com/radiant-network/radiant-fhir-transformers/pull/95) -  Add helper method to extract cols from viewDef - [1ec2e34c](https://github.com/radiant-network/radiant-fhir-transformers/commit/1ec2e34c514a14f8798b2df3dde28591733a7f3c) by [haynescd](https://github.com/haynescd)


## Release 1.0.0

### Summary

- Emojis: 💥 x1
- Categories: Additions x1

### New features and changes

- [#93](https://github.com/radiant-network/radiant-fhir-transformers/pull/93) - 💥 Migrate to using SQL-on-FHIR standard - [065cdd04](https://github.com/radiant-network/radiant-fhir-transformers/commit/065cdd040acd9484930da81c2539de368f961ef5) by [znatty22](https://github.com/znatty22)


## Release 0.14.0

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#88](https://github.com/radiant-network/radiant-fhir-transformers/pull/88) -  fix schema to include type in list of patient_links - [60c21446](https://github.com/radiant-network/radiant-fhir-transformers/commit/60c21446d7be86355c82a30c80b24c7884566d8a) by [haynescd](https://github.com/haynescd)


## Release 0.13.1

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#84](https://github.com/radiant-network/radiant-fhir-transformers/pull/84) -  Refactor patient transformer - [34f23916](https://github.com/radiant-network/radiant-fhir-transformers/commit/34f23916ae8a5bfffbacf7534ee06a50174d5176) by [calkinsh](https://github.com/calkinsh)


## Release 0.13.0

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#85](https://github.com/radiant-network/radiant-fhir-transformers/pull/85) -  :bug: Update json encode to default to str - [8d48a08a](https://github.com/radiant-network/radiant-fhir-transformers/commit/8d48a08ac7fdd34c29c0bce06a486b992e8b3a0d) by [haynescd](https://github.com/haynescd)


## Release 0.12.0

### Summary

- Emojis: ? x2
- Categories: Other Changes x2

### New features and changes

- [#82](https://github.com/radiant-network/radiant-fhir-transformers/pull/82) -  Create raw fhir table - [601e6107](https://github.com/radiant-network/radiant-fhir-transformers/commit/601e610776e42c45b93722ebd6671ba68a9ad733) by [haynescd](https://github.com/haynescd)
- [#81](https://github.com/radiant-network/radiant-fhir-transformers/pull/81) -  update medication ingredient transformer to include reference and cod… - [7b758a5c](https://github.com/radiant-network/radiant-fhir-transformers/commit/7b758a5cd9224738820c306b985b0c1303a42a9f) by [calkinsh](https://github.com/calkinsh)


## Release 0.11.0

### Summary

- Emojis: 🐛 x1, ✨ x2
- Categories: Additions x2, Fixes x1

### New features and changes

- [#79](https://github.com/radiant-network/radiant-fhir-transformers/pull/79) - 🐛 [PLAT-349] Fix Typo in Immunization Mapping - [b1510d5b](https://github.com/radiant-network/radiant-fhir-transformers/commit/b1510d5b523e0e27d9bef422de4abd17efbf2094) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#77](https://github.com/radiant-network/radiant-fhir-transformers/pull/77) - ✨ [PLAT-324] Add Binary Transformer Class - [0d3f5d4c](https://github.com/radiant-network/radiant-fhir-transformers/commit/0d3f5d4ccf3c01bc00959d182798e3c462fa01cc) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#75](https://github.com/radiant-network/radiant-fhir-transformers/pull/75) - ✨ Add Missing Elements and Subelements to Observation Transformer Classes - [1240a692](https://github.com/radiant-network/radiant-fhir-transformers/commit/1240a69232aa0af02e5c7ce2eb1091af77b5c93e) by [liberaliscomputing](https://github.com/liberaliscomputing)


## Release 0.10.0

### Summary

- Emojis: ✨ x2
- Categories: Additions x2

### New features and changes

- [#63](https://github.com/radiant-network/radiant-fhir-transformers/pull/63) - ✨ [D3B-1426] Add Appointment Transformer Classes - [e2e0c054](https://github.com/radiant-network/radiant-fhir-transformers/commit/e2e0c05419212548676d901e3b1184ec07785b0a) by [awarkow](https://github.com/awarkow)
- [#69](https://github.com/radiant-network/radiant-fhir-transformers/pull/69) - ✨ Add Missing Elements and Subelements to DocumentReference Transformer Classes - [688c5824](https://github.com/radiant-network/radiant-fhir-transformers/commit/688c5824d3ef3d1138a395cf4039b970b2a8834e) by [liberaliscomputing](https://github.com/liberaliscomputing)


## Release 0.9.0

### Summary

- Emojis: ✨ x7, ? x2
- Categories: Additions x7, Other Changes x2

### New features and changes

- [#68](https://github.com/radiant-network/radiant-fhir-transformers/pull/68) - ✨ [D3B-1580] Add Immunization Transformer Classes - [13eeecea](https://github.com/radiant-network/radiant-fhir-transformers/commit/13eeecea6e9e6cd76d7afcc35ead957f4a70d97e) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#67](https://github.com/radiant-network/radiant-fhir-transformers/pull/67) - ✨ [D3B-1585] Add RequestGroup Transformer Classes - [79e8ceb3](https://github.com/radiant-network/radiant-fhir-transformers/commit/79e8ceb3d0d2d43b5016113f93651941b5c67e3d) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#65](https://github.com/radiant-network/radiant-fhir-transformers/pull/65) - ✨ [D3B-1582] Add Coverage Transformer Classes - [88b9a940](https://github.com/radiant-network/radiant-fhir-transformers/commit/88b9a94055c248e89e1d04f54984558c3d4f0574) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#64](https://github.com/radiant-network/radiant-fhir-transformers/pull/64) - ✨ [D3B-1583] Add Goal Transformer Classes - [cc01c384](https://github.com/radiant-network/radiant-fhir-transformers/commit/cc01c384f9d0db6c367c48da538cdd0cbb89ddf8) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#61](https://github.com/radiant-network/radiant-fhir-transformers/pull/61) - ✨ [D3B-1584] Add RelatedPerson Transformer Classes - [f2839a41](https://github.com/radiant-network/radiant-fhir-transformers/commit/f2839a41390421d4b75972e5693227e133baab06) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#60](https://github.com/radiant-network/radiant-fhir-transformers/pull/60) - ✨ [D3B-1581] Add BodyStructure Transformer Classes - [6fce1fa9](https://github.com/radiant-network/radiant-fhir-transformers/commit/6fce1fa94fd7795f3a7759f89ec91980d20c9511) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#59](https://github.com/radiant-network/radiant-fhir-transformers/pull/59) - ✨ [D3B-1420] Add List Transformer Classes - [408bbf51](https://github.com/radiant-network/radiant-fhir-transformers/commit/408bbf51b460a6b91b19562b32f2cf79eb50cb4a) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#51](https://github.com/radiant-network/radiant-fhir-transformers/pull/51) -  [D3B-1417] Add Encounter Transformers - [f6acbd72](https://github.com/radiant-network/radiant-fhir-transformers/commit/f6acbd72666f8328140b304c267bf7bac88eb917) by [awarkow](https://github.com/awarkow)
- [#57](https://github.com/radiant-network/radiant-fhir-transformers/pull/57) -  D3b 1422 care plan transformer - [a091bbac](https://github.com/radiant-network/radiant-fhir-transformers/commit/a091bbac9b5dffb0de173c684cf604abb0e214b8) by [calkinsh](https://github.com/calkinsh)


## Release 0.8.0

### Summary

- Emojis: ✨ x6, ? x5
- Categories: Additions x6, Other Changes x5

### New features and changes

- [#56](https://github.com/radiant-network/radiant-fhir-transformers/pull/56) - ✨ [D3B-1428] Add CareTeam Transformer Classes - [ff756631](https://github.com/radiant-network/radiant-fhir-transformers/commit/ff756631749c26e5cc056407872c56c8cf2f3269) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#55](https://github.com/radiant-network/radiant-fhir-transformers/pull/55) - ✨ [D3B-1423] Add Consent Transformer Classes - [a2283586](https://github.com/radiant-network/radiant-fhir-transformers/commit/a228358654441e5fc9d93fb51abadb6c866c4de9) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#52](https://github.com/radiant-network/radiant-fhir-transformers/pull/52) -  [D3B 1416] develop AllergyIntolerance transformer - [72e26e7c](https://github.com/radiant-network/radiant-fhir-transformers/commit/72e26e7c1041b302d3a58fcc79e68886e4fdeea4) by [calkinsh](https://github.com/calkinsh)
- [#54](https://github.com/radiant-network/radiant-fhir-transformers/pull/54) - ✨ [D3B-1418] Add Provenance Transformer Classes - [66fa579d](https://github.com/radiant-network/radiant-fhir-transformers/commit/66fa579d8963f5389bbcfafde58f6adea8540c3d) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#39](https://github.com/radiant-network/radiant-fhir-transformers/pull/39) -  [D3B-1414] Add Condition Transformers - [a8e95155](https://github.com/radiant-network/radiant-fhir-transformers/commit/a8e9515571e2ad61a03bdf116691730c5a8bc829) by [awarkow](https://github.com/awarkow)
- [#44](https://github.com/radiant-network/radiant-fhir-transformers/pull/44) -  [D3B-1413] add Specimen Identifier transformer and test - [45982a1e](https://github.com/radiant-network/radiant-fhir-transformers/commit/45982a1e2988fba4db74b8b9a1a23c69ad702e35) by [calkinsh](https://github.com/calkinsh)
- [#49](https://github.com/radiant-network/radiant-fhir-transformers/pull/49) -  [D3B-1415] add diagnostic report transformers - [afd01ca6](https://github.com/radiant-network/radiant-fhir-transformers/commit/afd01ca61a05bb43f6f67f20e0cac111c05bb295) by [calkinsh](https://github.com/calkinsh)
- [#48](https://github.com/radiant-network/radiant-fhir-transformers/pull/48) - ✨ [D3B-1419] Add Location Transformer Classes - [6cb53639](https://github.com/radiant-network/radiant-fhir-transformers/commit/6cb536390f3cf4d5ca886a4b0f309bed93fef3be) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#38](https://github.com/radiant-network/radiant-fhir-transformers/pull/38) -  D3b-1425 servicerequest transformer - [1f90bf2f](https://github.com/radiant-network/radiant-fhir-transformers/commit/1f90bf2f5ddc225865b7d1b68f17cf6b8a238b0a) by [calkinsh](https://github.com/calkinsh)
- [#47](https://github.com/radiant-network/radiant-fhir-transformers/pull/47) - ✨ [D3B-1427] Add Organization Transformer Classes - [d5fd87db](https://github.com/radiant-network/radiant-fhir-transformers/commit/d5fd87db4a16db471bb2d97d3a2c54c8072091b1) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#46](https://github.com/radiant-network/radiant-fhir-transformers/pull/46) - ✨ [D3B-1424] Add Procedure Transformer Classes - [8f81036e](https://github.com/radiant-network/radiant-fhir-transformers/commit/8f81036e9629944ba42fb4c605e6a015f023eff5) by [liberaliscomputing](https://github.com/liberaliscomputing)


## Release 0.7.0

### Summary

- Emojis: ? x3, ✨ x2
- Categories: Additions x2, Other Changes x3

### New features and changes

- [#40](https://github.com/radiant-network/radiant-fhir-transformers/pull/40) -  D3b 1413 add specimen transformers - [d4e1acc4](https://github.com/radiant-network/radiant-fhir-transformers/commit/d4e1acc4ff1956ee023592bcd73d7cfc90919504) by [calkinsh](https://github.com/calkinsh)
- [#43](https://github.com/radiant-network/radiant-fhir-transformers/pull/43) - ✨ Add MedicationRequest Transformer Classes - [b32d7cc7](https://github.com/radiant-network/radiant-fhir-transformers/commit/b32d7cc7d956d153bb10467514c8c07dfc7d3936) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#36](https://github.com/radiant-network/radiant-fhir-transformers/pull/36) - ✨ Add Medication Transformer Classes - [bfe18d65](https://github.com/radiant-network/radiant-fhir-transformers/commit/bfe18d65efa556205a3e8fdefda6a42c5f5246d9) by [liberaliscomputing](https://github.com/liberaliscomputing)
- [#37](https://github.com/radiant-network/radiant-fhir-transformers/pull/37) -  Finish document reference - [ac52718e](https://github.com/radiant-network/radiant-fhir-transformers/commit/ac52718e245f82fcf1553e2074e3d0e18ecc6d2b) by [haynescd](https://github.com/haynescd)
- [#32](https://github.com/radiant-network/radiant-fhir-transformers/pull/32) -  Fix issues - [71924197](https://github.com/radiant-network/radiant-fhir-transformers/commit/71924197b20f2e920096dbf5e721e8445bbb6675) by [haynescd](https://github.com/haynescd)


## Release 0.6.0

### Summary

- Emojis: ? x2
- Categories: Other Changes x2

### New features and changes

- [#30](https://github.com/radiant-network/radiant-fhir-transformers/pull/30) -  :necktie: Add foreign_key field and DocumentReference - [a4060986](https://github.com/radiant-network/radiant-fhir-transformers/commit/a4060986ebaa801d71c1bec760905259d9fd1bec) by [haynescd](https://github.com/haynescd)
- [#28](https://github.com/radiant-network/radiant-fhir-transformers/pull/28) -  :bug: Check if str before stripping reference_id - [53e8d678](https://github.com/radiant-network/radiant-fhir-transformers/commit/53e8d6783fd365aa69d03b99a3637fa1dc223593) by [haynescd](https://github.com/haynescd)


## Release 0.5.0

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#26](https://github.com/radiant-network/radiant-fhir-transformers/pull/26) -  :bug: Filter out empty rows - [40135f3a](https://github.com/radiant-network/radiant-fhir-transformers/commit/40135f3a507bec96f6d46221199fca3df01bb497) by [haynescd](https://github.com/haynescd)


## Release 0.4.0

### Summary

- Emojis: ? x3
- Categories: Other Changes x3

### New features and changes

- [#24](https://github.com/radiant-network/radiant-fhir-transformers/pull/24) -  :bug: Remove Print in transformer - [92502460](https://github.com/radiant-network/radiant-fhir-transformers/commit/92502460a1c8e0eb279a40d061bdbc0033ca0894) by [haynescd](https://github.com/haynescd)
- [#22](https://github.com/radiant-network/radiant-fhir-transformers/pull/22) -  add based on subtype - [50a6c22b](https://github.com/radiant-network/radiant-fhir-transformers/commit/50a6c22ba846fa32afcd3cb7e9f72ecaa0978e7f) by [haynescd](https://github.com/haynescd)
- [#21](https://github.com/radiant-network/radiant-fhir-transformers/pull/21) -  add table-name to transformers - [7420a28d](https://github.com/radiant-network/radiant-fhir-transformers/commit/7420a28d0f6c18cbef4075290b6e0ddc6bd6d48e) by [haynescd](https://github.com/haynescd)


## Release 0.3.0

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#19](https://github.com/radiant-network/radiant-fhir-transformers/pull/19) -  Add observation subtypes - [78b503f9](https://github.com/radiant-network/radiant-fhir-transformers/commit/78b503f9115560af8dc72dcdc42edb78f0737d0b) by [haynescd](https://github.com/haynescd)


## Release 0.2.2

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#17](https://github.com/radiant-network/radiant-fhir-transformers/pull/17) -  Add id for subtypes - [a90694e1](https://github.com/radiant-network/radiant-fhir-transformers/commit/a90694e169da252ccb6adae435e81c8a066e0690) by [haynescd](https://github.com/haynescd)


## Release 0.2.1

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#15](https://github.com/radiant-network/radiant-fhir-transformers/pull/15) -  Add observation vital lab - [12cdd39f](https://github.com/radiant-network/radiant-fhir-transformers/commit/12cdd39fb11f490d0c12336640b7cbb6ac20de44) by [haynescd](https://github.com/haynescd)


## Release 0.2.0

### Summary

- Emojis: ? x2
- Categories: Other Changes x2

### New features and changes

- [#13](https://github.com/radiant-network/radiant-fhir-transformers/pull/13) -  :sparkles: Add initial Observation Resource support - [86891735](https://github.com/radiant-network/radiant-fhir-transformers/commit/8689173517594b2a97bb7f48c2577ada053599e9) by [haynescd](https://github.com/haynescd)
- [#12](https://github.com/radiant-network/radiant-fhir-transformers/pull/12) -  :bento: Add fields to Patient Transformer - [f549c8cb](https://github.com/radiant-network/radiant-fhir-transformers/commit/f549c8cba35e8bdfc7fb629810542c7d54852c8b) by [haynescd](https://github.com/haynescd)


## Release 0.1.1

### Summary

- Emojis: ? x1
- Categories: Other Changes x1

### New features and changes

- [#10](https://github.com/radiant-network/radiant-fhir-transformers/pull/10) -  :mute: Rm print stmt, set logging to debug - [5e8a8459](https://github.com/radiant-network/radiant-fhir-transformers/commit/5e8a8459d6f8646ef830830efa9781bd08db4fcd) by [znatty22](https://github.com/znatty22)


## Release 0.1.0

### Summary

- Emojis: ? x2, 👷 x1, ✨ x2
- Categories: Additions x2, Ops x1, Other Changes x2

### New features and changes

- [#8](https://github.com/radiant-network/radiant-fhir-transformers/pull/8) -  :bug: Revert back to old trigger - [5d82e7e6](https://github.com/radiant-network/radiant-fhir-transformers/commit/5d82e7e64f8d1c8b2f11d0f7af9b4d43ca58f907) by [znatty22](https://github.com/znatty22)
- [#6](https://github.com/radiant-network/radiant-fhir-transformers/pull/6) -  :bug: Fix workflow trigger - [ba0bea77](https://github.com/radiant-network/radiant-fhir-transformers/commit/ba0bea771d819b2fb2cc82c5be25b76317f5ff2e) by [znatty22](https://github.com/znatty22)
- [#3](https://github.com/radiant-network/radiant-fhir-transformers/pull/3) - 👷 Release workflow - [3e47b5d4](https://github.com/radiant-network/radiant-fhir-transformers/commit/3e47b5d4d2008a631bc70db6d203360ce1cc6c71) by [znatty22](https://github.com/znatty22)
- [#2](https://github.com/radiant-network/radiant-fhir-transformers/pull/2) - ✨ Setup FHIR transformers - [e2a91c47](https://github.com/radiant-network/radiant-fhir-transformers/commit/e2a91c473f95e3d0b1094d7aee852308f582ee25) by [znatty22](https://github.com/znatty22)
- [#1](https://github.com/radiant-network/radiant-fhir-transformers/pull/1) - ✨ Initialize repo - [4695e2f0](https://github.com/radiant-network/radiant-fhir-transformers/commit/4695e2f0f37c92dacbbb8331b970b8fda8f2ff76) by [znatty22](https://github.com/znatty22)


## Release 0.1.0

### Summary

- Emojis: ? x1, 👷 x1, ✨ x2
- Categories: Additions x2, Ops x1, Other Changes x1

### New features and changes

- [#6](https://github.com/radiant-network/radiant-fhir-transformers/pull/6) -  :bug: Fix workflow trigger - [ba0bea77](https://github.com/radiant-network/radiant-fhir-transformers/commit/ba0bea771d819b2fb2cc82c5be25b76317f5ff2e) by [znatty22](https://github.com/znatty22)
- [#3](https://github.com/radiant-network/radiant-fhir-transformers/pull/3) - 👷 Release workflow - [3e47b5d4](https://github.com/radiant-network/radiant-fhir-transformers/commit/3e47b5d4d2008a631bc70db6d203360ce1cc6c71) by [znatty22](https://github.com/znatty22)
- [#2](https://github.com/radiant-network/radiant-fhir-transformers/pull/2) - ✨ Setup FHIR transformers - [e2a91c47](https://github.com/radiant-network/radiant-fhir-transformers/commit/e2a91c473f95e3d0b1094d7aee852308f582ee25) by [znatty22](https://github.com/znatty22)
- [#1](https://github.com/radiant-network/radiant-fhir-transformers/pull/1) - ✨ Initialize repo - [4695e2f0](https://github.com/radiant-network/radiant-fhir-transformers/commit/4695e2f0f37c92dacbbb8331b970b8fda8f2ff76) by [znatty22](https://github.com/znatty22)


## Release 0.1.0

### Summary

- Emojis: 👷 x1, ✨ x2
- Categories: Additions x2, Ops x1

### New features and changes

- [#3](https://github.com/radiant-network/radiant-fhir-transformers/pull/3) - 👷 Release workflow - [3e47b5d4](https://github.com/radiant-network/radiant-fhir-transformers/commit/3e47b5d4d2008a631bc70db6d203360ce1cc6c71) by [znatty22](https://github.com/znatty22)
- [#2](https://github.com/radiant-network/radiant-fhir-transformers/pull/2) - ✨ Setup FHIR transformers - [e2a91c47](https://github.com/radiant-network/radiant-fhir-transformers/commit/e2a91c473f95e3d0b1094d7aee852308f582ee25) by [znatty22](https://github.com/znatty22)
- [#1](https://github.com/radiant-network/radiant-fhir-transformers/pull/1) - ✨ Initialize repo - [4695e2f0](https://github.com/radiant-network/radiant-fhir-transformers/commit/4695e2f0f37c92dacbbb8331b970b8fda8f2ff76) by [znatty22](https://github.com/znatty22)