# Changelog

## [0.10.5](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.10.4...v0.10.5) (2027-01-02)


### Bug Fixes

* **server:** add the types of the Homebox feed to the pipeline list ([#140](https://github.com/jpe-ansible/ansible-nautobot/issues/140)) ([3bab13b](https://github.com/jpe-ansible/ansible-nautobot/commit/3bab13bd8e90d68e4b2f96714646f6fea241093b))
* **server:** let the pipeline account view what the Homebox feed reads ([3bab13b](https://github.com/jpe-ansible/ansible-nautobot/commit/3bab13bd8e90d68e4b2f96714646f6fea241093b))

## [0.10.4](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.10.3...v0.10.4) (2026-12-28)


### Bug Fixes

* **renovate:** track every version pin ([#129](https://github.com/jpe-ansible/ansible-nautobot/issues/129)) ([e33c420](https://github.com/jpe-ansible/ansible-nautobot/commit/e33c4202671313c7a1dfb4388374d9ceee70a690))

## [0.10.3](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.10.2...v0.10.3) (2026-12-27)


### Performance

* **ci:** run the live reconciliation on two stacks with one shared database ([#127](https://github.com/jpe-ansible/ansible-nautobot/issues/127)) ([da64ed7](https://github.com/jpe-ansible/ansible-nautobot/commit/da64ed7e6239634b2e9696d34ffe187c01ae3284))

## [0.10.2](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.10.1...v0.10.2) (2026-12-27)


### Performance

* **molecule:** split live verification groups ([#124](https://github.com/jpe-ansible/ansible-nautobot/issues/124)) ([413c28a](https://github.com/jpe-ansible/ansible-nautobot/commit/413c28a6f7bb0962817c861da38ac29d251e432f))

## [0.10.1](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.10.0...v0.10.1) (2026-12-26)


### Performance

* **molecule:** cache migrated database and split checks ([#122](https://github.com/jpe-ansible/ansible-nautobot/issues/122)) ([ffbf3ce](https://github.com/jpe-ansible/ansible-nautobot/commit/ffbf3cebcb4ec2901add6f293ea31a60d529e378))

## [0.10.0](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.9.0...v0.10.0) (2026-12-23)


### Features

* declare the smart-home jobs repository ([#111](https://github.com/jpe-ansible/ansible-nautobot/issues/111)) ([eb6bdec](https://github.com/jpe-ansible/ansible-nautobot/commit/eb6bdec82674053768d65751910360a9edf592b2))

## [0.9.0](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.8.0...v0.9.0) (2026-12-20)


### Features

* **sync_in:** list each planned object in plan-only runs ([#109](https://github.com/jpe-ansible/ansible-nautobot/issues/109)) ([2c8e07f](https://github.com/jpe-ansible/ansible-nautobot/commit/2c8e07f71c98328ad43f58f4b05715567bd229aa))

## [0.8.0](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.7.3...v0.8.0) (2026-12-20)


### Features

* **sync_in:** name the curated site with sync_in_curated_site ([#107](https://github.com/jpe-ansible/ansible-nautobot/issues/107)) ([c36111d](https://github.com/jpe-ansible/ansible-nautobot/commit/c36111d21f046db99200e28e9b510f526e5a9494))

## [0.7.3](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.7.2...v0.7.3) (2026-12-20)


### Bug Fixes

* **build:** ship develop.yml in the collection archive ([#105](https://github.com/jpe-ansible/ansible-nautobot/issues/105)) ([6c787a0](https://github.com/jpe-ansible/ansible-nautobot/commit/6c787a0b2d69bf63e61a0589344dce4a0dcefaf0))

## [0.7.2](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.7.1...v0.7.2) (2026-12-12)


### Bug Fixes

* **ci:** run the merge gate on every result ([#99](https://github.com/jpe-ansible/ansible-nautobot/issues/99)) ([e17bfd1](https://github.com/jpe-ansible/ansible-nautobot/commit/e17bfd1391788f73d7111a8d1c3f1f852ae888c2))

## [0.7.1](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.7.0...v0.7.1) (2026-12-06)


### Bug Fixes

* **sync_out:** read the contract schema at floating v5 ([#96](https://github.com/jpe-ansible/ansible-nautobot/issues/96)) ([89be157](https://github.com/jpe-ansible/ansible-nautobot/commit/89be157ddcf1c0f0255e3b0228cecd77bc18228f))

## [0.7.0](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.6.1...v0.7.0) (2026-12-04)


### Features

* **agent:** zcode run j-babfe07614f88275 ([5156372](https://github.com/jpe-ansible/ansible-nautobot/commit/5156372bafb5a82461d5f79c89c5fcae861037fa))


### Bug Fixes

* point homelab-contracts references at jpe-ansible ([#85](https://github.com/jpe-ansible/ansible-nautobot/issues/85)) ([5156372](https://github.com/jpe-ansible/ansible-nautobot/commit/5156372bafb5a82461d5f79c89c5fcae861037fa))

## [0.6.1](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.6.0...v0.6.1) (2026-11-07)


### Bug Fixes

* **molecule:** assert the account filter contract instead of re-templating the role task ([#50](https://github.com/jpe-ansible/ansible-nautobot/issues/50)) ([340a642](https://github.com/jpe-ansible/ansible-nautobot/commit/340a642e3a18d3c4bcb79da84d4b0f082899abcb))

## [0.6.0](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.5.0...v0.6.0) (2026-10-26)


### Features

* **server:** limit account reconciliation to server_managed_account_names ([#47](https://github.com/jpe-ansible/ansible-nautobot/issues/47)) ([b48213c](https://github.com/jpe-ansible/ansible-nautobot/commit/b48213c214dfa42f3374f2d2a5a01beb76dd4bd1))

## [0.5.0](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.4.2...v0.5.0) (2026-10-25)


### Features

* **sync_out_homebox:** feed Nautobot hardware to Homebox as a CSV import ([#43](https://github.com/jpe-ansible/ansible-nautobot/issues/43)) ([8313469](https://github.com/jpe-ansible/ansible-nautobot/commit/8313469065a2c74ddc1d7b56227f3e7204d2053f))

## [0.4.2](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.4.1...v0.4.2) (2026-10-24)


### Bug Fixes

* use shared Molecule workflow ([6b9a977](https://github.com/jpe-ansible/ansible-nautobot/commit/6b9a9779db7210b980fc2c8bbd6242ec147e28b0))

## [0.4.1](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.4.0...v0.4.1) (2026-10-16)


### Bug Fixes

* align MCP publication contract ([47c31a5](https://github.com/jpe-ansible/ansible-nautobot/commit/47c31a53842d40b72a95acf5404eda5f96cfca88))
* align MCP publication contract ([f424dd6](https://github.com/jpe-ansible/ansible-nautobot/commit/f424dd6c74da7bec35f41430675f0663bea5f990))
* **server:** source the command environment from a protected file ([3788471](https://github.com/jpe-ansible/ansible-nautobot/commit/3788471c95e0dd43b925073ecfbee5d8d8879ec6))
* **server:** source the command environment from a protected file ([6fe4a73](https://github.com/jpe-ansible/ansible-nautobot/commit/6fe4a7393f12d3df18cb905f7a01898531005146))

## [0.4.0](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.3.1...v0.4.0) (2026-10-14)


### Features

* **server:** make the SSoT Bootstrap integration opt-in ([4c8153c](https://github.com/jpe-ansible/ansible-nautobot/commit/4c8153c72a2be571fce0e175771bd90facefe9be))
* **server:** make the SSoT Bootstrap integration opt-in ([3bb4886](https://github.com/jpe-ansible/ansible-nautobot/commit/3bb48868ff787c31dde38bf43161a251f62f87f5))


### Bug Fixes

* **server:** skip the return-code checks and web wait under check mode ([#24](https://github.com/jpe-ansible/ansible-nautobot/issues/24)) ([6ed22be](https://github.com/jpe-ansible/ansible-nautobot/commit/6ed22be386ba6d415e2d0cb649626d1931e17179))

## [0.3.1](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.3.0...v0.3.1) (2026-10-14)


### Bug Fixes

* **server:** disable become on controller-delegated tasks with the variable ([#22](https://github.com/jpe-ansible/ansible-nautobot/issues/22)) ([5e6840e](https://github.com/jpe-ansible/ansible-nautobot/commit/5e6840e9aa666e23461cb02cb02de137d1cb4f57))

## [0.3.0](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.2.1...v0.3.0) (2026-10-14)


### Features

* **server:** tag the role into install, migrate and config stages ([#18](https://github.com/jpe-ansible/ansible-nautobot/issues/18)) ([9a62d63](https://github.com/jpe-ansible/ansible-nautobot/commit/9a62d63ef6f8bc4b0148bd56261ca7acfc652a57))

## [0.2.1](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.2.0...v0.2.1) (2026-10-13)


### Bug Fixes

* **server:** render Bootstrap model selection as Python literals ([#14](https://github.com/jpe-ansible/ansible-nautobot/issues/14)) ([a818358](https://github.com/jpe-ansible/ansible-nautobot/commit/a8183583df8a061ce96946a7ac65ec0d5638eb2e))

## [0.2.0](https://github.com/jpe-ansible/ansible-nautobot/compare/v0.1.0...v0.2.0) (2026-10-12)


### Features

* add the Bootstrap data and usage guide ([#2](https://github.com/jpe-ansible/ansible-nautobot/issues/2)) ([9d242d6](https://github.com/jpe-ansible/ansible-nautobot/commit/9d242d63b623aebdf25960447a0a920d9a2a981e))
* add the collection scaffold ([#1](https://github.com/jpe-ansible/ansible-nautobot/issues/1)) ([94e1eae](https://github.com/jpe-ansible/ansible-nautobot/commit/94e1eae936fccff1b2a39a30a5c73a6be1b191f4))
* add the drift role ([#5](https://github.com/jpe-ansible/ansible-nautobot/issues/5)) ([6ac42c7](https://github.com/jpe-ansible/ansible-nautobot/commit/6ac42c71063f436b9f3057dede73660322e1ff40))
* add the live Molecule scenario ([#9](https://github.com/jpe-ansible/ansible-nautobot/issues/9)) ([8eca41e](https://github.com/jpe-ansible/ansible-nautobot/commit/8eca41ef7ea8af870729cbad638d89f06c2faf82))
* add the preflight role ([#4](https://github.com/jpe-ansible/ansible-nautobot/issues/4)) ([b1e1f26](https://github.com/jpe-ansible/ansible-nautobot/commit/b1e1f26680def269b931ab9d8102c280f4682ce9))
* add the server role ([#8](https://github.com/jpe-ansible/ansible-nautobot/issues/8)) ([708fcc7](https://github.com/jpe-ansible/ansible-nautobot/commit/708fcc7127ba6d40ae34bd39ac2aa38e86607241))
* add the sync_in role ([#7](https://github.com/jpe-ansible/ansible-nautobot/issues/7)) ([677435e](https://github.com/jpe-ansible/ansible-nautobot/commit/677435eeb18222218a733b851af856988c798cf9))
* add the sync_out role ([9709752](https://github.com/jpe-ansible/ansible-nautobot/commit/9709752040e349d765bb400cb688dce2c282dec4))
* add the sync_out role ([89b6796](https://github.com/jpe-ansible/ansible-nautobot/commit/89b679664cd1e8ed2bb2e2e9baa405b97fecc8d2))
* add the url_guard role ([#3](https://github.com/jpe-ansible/ansible-nautobot/issues/3)) ([a9f3167](https://github.com/jpe-ansible/ansible-nautobot/commit/a9f316735fb34170c5a80d01d885946bfd8fa15d))


### Bug Fixes

* **ci:** run the full Molecule suite when no scenario filter matches ([#11](https://github.com/jpe-ansible/ansible-nautobot/issues/11)) ([2b1232b](https://github.com/jpe-ansible/ansible-nautobot/commit/2b1232bd1f0186e8e048281636b9ee03f573234e))

## Changelog
