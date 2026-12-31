# Changelog

## [0.8.0](https://github.com/DYung26/mcp-shell/compare/v0.7.1...v0.8.0) (2026-12-31)


### Features

* add allowed commands policy handler ([310fb42](https://github.com/DYung26/mcp-shell/commit/310fb423379b6b3f1e3b23a1ae924738dd5a49e0))
* add privileged operation handler ([2b8fd06](https://github.com/DYung26/mcp-shell/commit/2b8fd06efef6567662fa954624473ef9a6765c09))
* AST-based command unfurling for secure mode ([6ef72cd](https://github.com/DYung26/mcp-shell/commit/6ef72cdeb757a77778da3678bbe5d704752d0d5b))
* AST-based command unfurling for secure mode ([9654784](https://github.com/DYung26/mcp-shell/commit/9654784876fe42669c02fd6d1e5f5d3dbb3a4da6))
* change to yaml for sec config ([b9f3cd2](https://github.com/DYung26/mcp-shell/commit/b9f3cd286e48f48fea02420ac12229227cbcee14))
* **dotfiles:** carry project-specific mcp-shell configs in repo ([386e310](https://github.com/DYung26/mcp-shell/commit/386e3107468ddfced02645054e54666a2e217132))
* expose allowed commands policy ([bf29f2f](https://github.com/DYung26/mcp-shell/commit/bf29f2fc4d7375f5a6442c671f2211aa0718a6a8))
* expose allowed commands policy ([6d5bfe3](https://github.com/DYung26/mcp-shell/commit/6d5bfe395d210274a30f0f76fe37f368e202783c))
* primer ([1531906](https://github.com/DYung26/mcp-shell/commit/153190684eb7d14a893727bc7ac845649a5aa25d))
* publish Docker image to Docker Hub on release ([87eec2f](https://github.com/DYung26/mcp-shell/commit/87eec2fd39269e35c88ee58bb94a6afb96973df2))
* publish Docker image to Docker Hub on release ([99314e3](https://github.com/DYung26/mcp-shell/commit/99314e3cc236dc2c69341bdb1074071e60e119e1))
* register privileged operation tools ([100f9ab](https://github.com/DYung26/mcp-shell/commit/100f9ab7d0b17533f3a1d5a82eec6553e6a58328))
* security context ([9edc12f](https://github.com/DYung26/mcp-shell/commit/9edc12f4a55a485d97506200faaf70ec1ab8cd68))
* **security:** add bash/sh wrapper hint when non-allowlisted command is rejected ([#16](https://github.com/DYung26/mcp-shell/issues/16)) ([6780016](https://github.com/DYung26/mcp-shell/commit/67800160df21f2a29e71eaebfcb624e31216b3eb))
* **shell:** add durable background command jobs ([#5](https://github.com/DYung26/mcp-shell/issues/5)) ([09b3bd5](https://github.com/DYung26/mcp-shell/commit/09b3bd5c54fba1a9da47e090ef82d46a4de2c2df))
* **shell:** hand off long-running commands and paginate jobs ([f898a03](https://github.com/DYung26/mcp-shell/commit/f898a03e0f36b5878fd76b946993ac4c67a65fad))
* **systemd:** move mcp-shell-proxy user systemd unit into project repo ([#12](https://github.com/DYung26/mcp-shell/issues/12)) ([ed36037](https://github.com/DYung26/mcp-shell/commit/ed36037ef2a6906d8420f1d2b9533a3ad19bd2f8))


### Bug Fixes

* check shell meta-characters ([4fb7e61](https://github.com/DYung26/mcp-shell/commit/4fb7e61b9cd29d94d4ac5c6b41959130592d8a4a))
* check shell meta-characters ([14ca5d8](https://github.com/DYung26/mcp-shell/commit/14ca5d84d9a02610f3c5506dd7c808e7f11e5ea1))
* **ci:** enable PR-Agent synchronize reviews, head-SHA receipt, and OpenCode install retries ([#15](https://github.com/DYung26/mcp-shell/issues/15)) ([b8e46c2](https://github.com/DYung26/mcp-shell/commit/b8e46c28f1b685b23fb3b023abfbfa2fe12dcab3))
* **ci:** harden PR-Agent and OpenCode workflows per review feedback ([477a89a](https://github.com/DYung26/mcp-shell/commit/477a89ab5a8644cadba57c96d02bfc943e25ec1e))
* **ci:** update PR-Agent and OpenCode workflows to live Gemini and OpenRouter free models ([ae2c1e0](https://github.com/DYung26/mcp-shell/commit/ae2c1e0b8fd12024073aa972a960e7fbc40213b1))
* enforce blocked_patterns and blocked_commands in secure mode ([65a2b3d](https://github.com/DYung26/mcp-shell/commit/65a2b3d1d4ab8edf252a2848c78a79e25b5e3ab8))
* **jobs:** automatically prune completed job records ([848ba0f](https://github.com/DYung26/mcp-shell/commit/848ba0f4fbcfa92e20e5efc0b3c19d769b44198f))
* **jobs:** prune oldest completed records automatically ([4ce9c4e](https://github.com/DYung26/mcp-shell/commit/4ce9c4e60870933a7cd4db5553573370fc11cec0))
* **jobs:** reap detached background workers ([#7](https://github.com/DYung26/mcp-shell/issues/7)) ([1fd729f](https://github.com/DYung26/mcp-shell/commit/1fd729f631959ef9d6ae607abbee3c11c76b67f8))
* **jobs:** report missing jobs clearly ([#11](https://github.com/DYung26/mcp-shell/issues/11)) ([731caa5](https://github.com/DYung26/mcp-shell/commit/731caa5f0e887e82e85ed4b1a292d2b483c9b67a))
* make run-as-user handling platform-specific ([bce5451](https://github.com/DYung26/mcp-shell/commit/bce545124ff994883a8fce0763f7fee9f3437e17))
* make secure mode the default and keep interpreters out of the allowlist ([f31377f](https://github.com/DYung26/mcp-shell/commit/f31377fce6ec31114e5a4398c0e5270552bce09f))
* secure mode by default + keep interpreters out of the allowlist ([df02c8c](https://github.com/DYung26/mcp-shell/commit/df02c8c74044a950d5c085626da8de49c7551cd5))
* **security:** block relative and quoted credential paths ([a6018dc](https://github.com/DYung26/mcp-shell/commit/a6018dcd5f5d475a96380ba3f249bc563825683e))
* **security:** deny-by-default argument allowlist for governed binaries ([ac4af99](https://github.com/DYung26/mcp-shell/commit/ac4af997ae1d1eb2adf0d0878b10a9fecf01ea1d))
* **security:** deny-by-default argument allowlist for governed binaries ([120aec2](https://github.com/DYung26/mcp-shell/commit/120aec2eed1fe750d9821e3943039597b855da1c))
* **security:** disable Go MPTCP listener defaults ([3af2c01](https://github.com/DYung26/mcp-shell/commit/3af2c01f972be818f2cd2ecad4789d5fa9ddd326))
* **shell:** separate foreground and background timeouts ([#10](https://github.com/DYung26/mcp-shell/issues/10)) ([a82769a](https://github.com/DYung26/mcp-shell/commit/a82769aa968aa45401008ec722a18d93c3d9ba18))

## [0.7.1](https://github.com/sonirico/mcp-shell/compare/v0.7.0...v0.7.1) (2026-08-16)


### Bug Fixes

* **security:** deny-by-default argument allowlist for governed binaries ([ac4af99](https://github.com/sonirico/mcp-shell/commit/ac4af997ae1d1eb2adf0d0878b10a9fecf01ea1d))
* **security:** deny-by-default argument allowlist for governed binaries ([120aec2](https://github.com/sonirico/mcp-shell/commit/120aec2eed1fe750d9821e3943039597b855da1c))

## [0.7.0](https://github.com/sonirico/mcp-shell/compare/v0.6.0...v0.7.0) (2026-06-14)


### Features

* AST-based command unfurling for secure mode ([6ef72cd](https://github.com/sonirico/mcp-shell/commit/6ef72cdeb757a77778da3678bbe5d704752d0d5b))
* AST-based command unfurling for secure mode ([9654784](https://github.com/sonirico/mcp-shell/commit/9654784876fe42669c02fd6d1e5f5d3dbb3a4da6))
