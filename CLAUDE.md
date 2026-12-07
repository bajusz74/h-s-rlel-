# CLAUDE.md

## NAS hozzáférés

A helyi hálózaton van egy NAS (`csibenas`, fix cím: **192.168.1.25**), ami a projektekhez közös tárhelyet és szolgáltatásokat ad. Csak a helyi hálózatról érhető el.

- **Fájlmegosztás (Windows):** `\\192.168.1.25\nas`, a gépeken `Z:` meghajtóként csatolva. Belépés: `feri` felhasználó, vendég-hozzáférés nincs.
- **SSH:** `ssh root@192.168.1.25`. A megosztás a NAS-on belül: `/srv/dev-disk-by-uuid-e72530c7-a6dd-4e20-a24b-4cb57e547fd6/nas/`
- **Szolgáltatások:**
  - MQTT bróker (Mosquitto): `192.168.1.25:1883`, jelszó nélkül
  - Grafana: `http://192.168.1.25:3000`
  - NAS kezelőfelület (OpenMediaVault): `http://192.168.1.25`
  - InfluxDB: csak a NAS-on belülről (`127.0.0.1:8086`), adat Telegrafon/MQTT-n keresztül kerül bele

### A repó másolata a NAS-on

Ennek a repónak (és a fiók összes repójának) tükre itt van: `Z:\fejlesztes\github\<repó neve>`. A NAS 10 percenként magától letölti a GitHubról a változásokat (csak GitHub → NAS irányban).

- A NAS-on lévő másolat **tükör, nem munkamappa**: ott ne szerkessz. A változtatás commit + push formában a GitHubra menjen, a NAS pár percen belül átveszi.
- Klónozás a NAS-ról (pl. internet nélkül):
  `git clone ssh://root@192.168.1.25/srv/dev-disk-by-uuid-e72530c7-a6dd-4e20-a24b-4cb57e547fd6/nas/fejlesztes/github/<repó>`

Részletes leírás a NAS-on: `Z:\fejlesztes\OLVASS_EL.txt`. Jelszót, tokent ne írj ebbe a fájlba és ne tegyél a repóba.
