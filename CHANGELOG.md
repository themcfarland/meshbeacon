# Changelog

## 1.0.0 (2026-12-28)


### Features

* Add advanced features (PWA, offline maps, rules engine, analytics) ([8325d44](https://github.com/themcfarland/meshbeacon/commit/8325d44f4d70b2e2459ad1123175dd3bb6e22780))
* add BunkerWeb WAF as reverse proxy ([7df14db](https://github.com/themcfarland/meshbeacon/commit/7df14db3e6a7ff940d51d14af0a4b1038451f7be))
* add global toggle for OSM vs Offline Map ([f9c8d63](https://github.com/themcfarland/meshbeacon/commit/f9c8d631020d8afbe9299200fbc91ff9657e5250))
* Add observability and health checks ([2dfb423](https://github.com/themcfarland/meshbeacon/commit/2dfb423bd21540380ab009dd06fec015ef6ef6fa))
* add offline map upload via dashboard ([fef26d2](https://github.com/themcfarland/meshbeacon/commit/fef26d2a98db77b05ef5c622020cb63ab9fed761))
* add TAK integration bridge ([7d6fabc](https://github.com/themcfarland/meshbeacon/commit/7d6fabc14dedf5b71ff44068e45634e61c7a0e0a))
* add telegram logs view and recording ([ea40196](https://github.com/themcfarland/meshbeacon/commit/ea401965f1a6c5fce67dd0106f6017912518dcad))
* complete MeshBeacon rebranding, UI enhancements, and TAK bridge integration ([b8b6547](https://github.com/themcfarland/meshbeacon/commit/b8b6547f37785be7bce79dbac1bab579436d6d36))
* refactor dashboard and kiosk to support full light theme ([feed775](https://github.com/themcfarland/meshbeacon/commit/feed7751cb5c043b1f882c4bdfd18bc57360e202))
* Set default admin credentials and fix WAF reverse proxy ([f359290](https://github.com/themcfarland/meshbeacon/commit/f359290e335ddfeaa3f2f6cbdcfa7511c8a26885))


### Bug Fixes

* add missing livewire/volt dependency ([8c03394](https://github.com/themcfarland/meshbeacon/commit/8c033944efda930523db52f4a1354b5ab2fff7ba))
* add TAK Logs and Telegram Logs to header navigation ([346e0a5](https://github.com/themcfarland/meshbeacon/commit/346e0a56f432c0b694aba26e4b53bc4cc2dd72d1))
* align TAK and Telegram log viewers with dashboard theme ([4c057a8](https://github.com/themcfarland/meshbeacon/commit/4c057a8cf572f3383a2ec6a1163149ba9a756503))
* default installer to GHCR image and fix release artifact workflow ([38d3436](https://github.com/themcfarland/meshbeacon/commit/38d3436a33b31e221663cc7f0ac2697924446eec))
* default installer to GHCR images due to proprietary composer dependencies ([8f24f41](https://github.com/themcfarland/meshbeacon/commit/8f24f41ebd383dc9b62b13620f8511ab76e1ef1e))
* Disable BunkerWeb default server to prevent generating page on localhost ([8c493b2](https://github.com/themcfarland/meshbeacon/commit/8c493b221a224e1c4e243b38b5fb524ca959839b))
* freebsd mqtt perm, docker secret, dark tooltip ([e405b9e](https://github.com/themcfarland/meshbeacon/commit/e405b9eac3ee8e675c1bb3c713741639bc0db382))
* **freebsd:** use pre-compiled github releases artifact for installation ([393e064](https://github.com/themcfarland/meshbeacon/commit/393e064c9a0d33269e47ab1d158a6c79cd80e217))
* increase Livewire global upload limit to 500MB for mbtiles ([5927259](https://github.com/themcfarland/meshbeacon/commit/59272592d4e452a5922a5c5954f7b2b79a335ddd))
* increase NGINX upload limit for map files ([c8c56d4](https://github.com/themcfarland/meshbeacon/commit/c8c56d4c1a02514981af1cb36ec3ccfe88e2c862))
* **map:** make waterway lines visually distinct from water fill ([15c4494](https://github.com/themcfarland/meshbeacon/commit/15c4494eb254b946706eb0db633cc09dcb17cd1c))
* missing [@endif](https://github.com/endif) in app layout ([576e2f0](https://github.com/themcfarland/meshbeacon/commit/576e2f04e23502549bf0596cf8ed9fe743f03706))
* prioritize offline map over OpenStreetMap when installed ([f3137e6](https://github.com/themcfarland/meshbeacon/commit/f3137e637e41d3877248b6ae9edd36022bab4562))
* Register missing observability routes in web.php ([187d345](https://github.com/themcfarland/meshbeacon/commit/187d345c2c51740998141dcbee4f8230378ad3d2))
* resolve file move logic for offline map uploads ([c559f0b](https://github.com/themcfarland/meshbeacon/commit/c559f0bac75ba2fbec0eb9e2a32bfb7c1f5ddc22))
* responsive flex-wrap for dashboard buttons ([9f712a1](https://github.com/themcfarland/meshbeacon/commit/9f712a13a0d71df81fec1d4d2e2593cc28e20da4))
* TAKBridge diagram ([96bdc4a](https://github.com/themcfarland/meshbeacon/commit/96bdc4a6603a3befd33b57807ce51bbf4305375f))
* update GHCR image references to official upstream repository ([000e0e8](https://github.com/themcfarland/meshbeacon/commit/000e0e865801d4c7084282e3ce97de2048e4ff1d))


### Performance Improvements

* bypass Laravel to serve map tiles directly via lightweight PHP script ([8b8c458](https://github.com/themcfarland/meshbeacon/commit/8b8c458caac668bd7f3023839c0365b68d9c592b))
