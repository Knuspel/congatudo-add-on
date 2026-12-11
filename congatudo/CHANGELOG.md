# Changelog

## 2026.12.8 - 2026-12-11

- Update base image to [Congatudo 2026.12.8](https://github.com/knuspel/Congatudo/releases/tag/2026.12.8)
- Fix event interaction payloads and make pending-map dismissal non-blocking

## 2026.12.7 - 2026-12-11

- Use the detailed robot icon in the menu; keep the modern map icon
- **Superseded by 2026.12.8:** the container build did not complete

## 2026.12.6 - 2026-12-11

- Update base image to [Congatudo 2026.12.6](https://github.com/knuspel/Congatudo/releases/tag/2026.12.6)
- Fix the modern robot icon rendering in the menu and its size on the map

## 2026.12.5 - 2026-12-11

- Update base image to [Congatudo 2026.12.5](https://github.com/knuspel/Congatudo/releases/tag/2026.12.5)
- Sync with upstream and add configurable map measurement and zone-order labels

## 2026.12.4 - 2026-12-11

- Update base image to [Congatudo 2026.12.4](https://github.com/knuspel/Congatudo/releases/tag/2026.12.4)
- Fix event interactions, including accepting or rejecting a pending map change

## 2026.12.3 - 2026-12-10

- Update base image to [Congatudo 2026.12.3](https://github.com/knuspel/Congatudo/releases/tag/2026.12.3)
- Build-fix release with the 2026.12.2 segment fixes and updated docs

## 2026.12.2 - 2026-12-10

- Fill hollow Cecotec segments so their rooms render and can be selected
- **Superseded by 2026.12.3:** the 2026.12.2 amd64 container build was incomplete

## 2026.12.1 - 2026-12-10

- Update base image to [Congatudo 2026.12.1](https://github.com/knuspel/Congatudo/releases/tag/2026.12.1)
- Fix missing Cecotec segment areas and make segment labels clickable

## 2026.12 - 2026-12-10

- Update base image to [Congatudo 2026.12.0](https://github.com/knuspel/Congatudo/releases/tag/2026.12.0)
- Add native edge cleaning, zone/segment iteration support, safer stop handling, and faster Wi-Fi scans

## 2026.10 - 2026-10-22

- Update base image to [Congatudo 2026.10.0](https://github.com/knuspel/Congatudo/releases/tag/2026.10.0)


## 2024.04 - 2024-04-28

- Update base image to [Congatudo 2024.04](https://github.com/congatudo/Congatudo/releases/tag/2024.04)

## 2023.12 - 2024-04-02

- Update base image to [Congatudo 2023.12](https://github.com/congatudo/Congatudo/releases/tag/2023.12)

## 2023.05 - 2023-05-22

- Update base image to [Congatudo 2023.05](https://github.com/congatudo/Congatudo/releases/tag/2023.05)

## 2023.04 - 2023-04-24

- Update base image to [Congatudo 2023.04](https://github.com/congatudo/Congatudo/releases/tag/2023.04)

## 2023.03.0 - 2023-03-11

- Update base image to [Congatudo 2023.03.0](https://github.com/congatudo/Congatudo/releases/tag/2023.03.0)

## 2023.02.1 - 2023-02-22

- Update base image to [Congatudo 2023.02.1](https://github.com/congatudo/Congatudo/releases/tag/2023.02.1)

## 2023.02.0 - 2023-02-12

- Update base image to [Congatudo 2023.02.0](https://github.com/congatudo/Congatudo/releases/tag/2023.02.0)

## 0.2.5 - 2022-10-21

- Update base image to [Valetudo 2022.09.0](https://github.com/Hypfer/Valetudo/releases/tag/2022.09.0)

## 0.2.4

- Update base image to [Valetudo 2022.02.0](https://github.com/Hypfer/Valetudo/releases/tag/2022.02.0)
- Fix swagger inside Ingress
- Add Valetudo event when a map is pending
- Fix armv7 memory issues

## 0.2.3

- Update base image to [Valetudo 2022.01.0](https://github.com/Hypfer/Valetudo/releases/tag/2022.01.0)

## 0.2.2

- Branding and renaming add-on

## 0.2.1

- Update base image to [Valetudo 2021.09.1](https://github.com/Hypfer/Valetudo/releases/tag/2021.09.1)

## 0.2.0

- BREAKING CHANGE: Valetudo configuration has been changed.
  You will need to setup again the `robot.implementation` in your `/config/valetudo.json` and restore your settings from `/config/valetudo.json.backup`.
  If your device shows up with different id, check the config in `mqtt.identity`.
- Update base image to [Valetudo 2021.09.0](https://github.com/Hypfer/Valetudo/releases/tag/2021.09.0)

## 0.1.8

- Update base image to [Valetudo 2021.08.1](https://github.com/Hypfer/Valetudo/releases/tag/2021.08.1)

## 0.1.7

- Update base image to [Valetudo 2021.08.0](https://github.com/Hypfer/Valetudo/releases/tag/2021.08.0)
- Fix battery min value

## 0.1.6

- Update base image to [Valetudo 2021.07.1](https://github.com/Hypfer/Valetudo/releases/tag/2021.07.1)

## 0.1.5

- Update base image to [Valetudo 2021.07.0](https://github.com/Hypfer/Valetudo/releases/tag/2021.07.0)
- Restore zones button in the UI
- Add PendingMapChangeHandlingCapability

## 0.1.4

- Due to a new Valetudo configuration validator tool, Fix ports in config file
- Swagger enabled

## 0.1.3

- Update base image to [Valetudo 2021.06.0](https://github.com/Hypfer/Valetudo/releases/tag/2021.06.0)

## 0.1.2

- Add `debug` configuration option

## 0.1.1

- Add auto configurator

## 0.1.0

- Initial release
