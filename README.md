# Feberis GPS Diagnostic

Official GPS diagnostic application for the [SAPSAN Feberis Pro](https://sapsan-sklep.pl/en/products/feberis-pro-en) expansion module for Flipper Zero.

The application verifies that the Feberis Pro GPS module sends valid NMEA data in every supported switch configuration. It is intended for customer diagnostics and SAPSAN technical support.

## Download

[Download the latest `feberis_gps_diag.fap`](https://github.com/SAPSAN-CYBERSEC/feberis-gps-diagnostic/releases/latest/download/feberis_gps_diag.fap)

## Installation

1. Download `feberis_gps_diag.fap`.
2. Copy it to the `apps/GPIO` directory on the Flipper Zero SD card.
3. Connect Feberis Pro to the Flipper Zero.
4. Open **Apps → GPIO → Feberis GPS Diag**.

## Guided diagnostic test

The application guides the user through the complete test. No manual configuration inside the application is required.

It tests GPS communication in these modes:

1. ESP32 — switches: `DOWN / DOWN / DOWN`
2. CC1101 430 MHz — switches: `DOWN / UP / UP`
3. CC1101 900 MHz — switches: `UP / UP / UP`

For each mode, set the switches as shown on the Flipper Zero screen and press **OK**. The application waits for a new valid NMEA message before passing the mode.

A GPS position fix is not required to pass the communication test. Valid NMEA data confirms that the GPS module and its UART connection are operating.

## Results

After all three tests, the application:

- displays a three-page diagnostic report on the Flipper Zero screen;
- tells the user when to take a photo of each page;
- saves a detailed text report as `report.txt`.

The report is stored at:

```text
/ext/apps_data/feberis_gps_diag/report.txt
```

Possible results:

| Result | Meaning |
|---|---|
| `PASS` | A new valid NMEA message was received in this switch mode. |
| `NO DATA` | No UART data was received on Flipper Zero RX pin 16. |
| `BAD NMEA` | UART data was received, but no valid NMEA message was detected. |
| `UART BUSY` | Another Flipper service is using LPUART pins 15 and 16. |

## Technical information

- UART: LPUART, `115200 baud`, `8N1`
- Flipper Zero LPUART TX: physical pin 15
- Flipper Zero LPUART RX / GPS data input: physical pin 16
- The application is receive-only and disables its TX direction.
- Marauder firmware is not required for the diagnostic test.

## Feberis Pro

Product information and ordering:

[Feberis Pro at the official SAPSAN Store](https://sapsan-sklep.pl/en/products/feberis-pro-en)
