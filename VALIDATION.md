# Validation

## Automated checks

35 hardware-free regression tests cover register decoding and malformed responses; mandatory thresholds and firmware emergencies; notification failure isolation; shutdown retry and single-flight behavior; blocked I²C reads; bounded queues; entity-independent polling; and shutdown/unload cleanup. Tests use explicit fake Home Assistant services, not a full HA test harness.

## Live commissioning — 20 November 2026

Tested with Raspberry Pi 5, HAOS 18.5, Core 2026.11.2, Python 3.14.10 and PiPower 5 firmware 2.0.9:

- Configuration/options flows, all 18 entities, polling and reload.
- External-power loss/restoration and notification delivery.
- Low-battery warning and final shutdown notification.
- Automatic threshold shutdown at a temporary 90% threshold: Core exited cleanly, host shutdown proceeded, UPS output and Pi indicators went out.
- Automatic startup on external-power restoration without pressing a button.
- Normal 30% warning / 20% shutdown restored; healthy polling and charging after recovery.
- No undervoltage flags or storage-corruption errors in the collected logs.

A one-shot shutdown listener cleanup error found during commissioning was corrected and covered by a regression test. It did not recur during the subsequent actual shutdown test.

These results cover one hardware installation. Depletion to 20%, prolonged outages, all firmware variants and operation during a stalled Core were not validated. The 1.0.0 release changes metadata, documentation and the default example notification script; the commissioned protection logic is unchanged.

## Independent field tests — 26 December 2026

Thanks to [@basile-done](https://github.com/basile-done) for testing on a second Raspberry Pi 5 with HAOS 18.5, Core 2026.12.3 and PiPower 5 firmware 2.0.9. Both runs used a 30% warning and 20% shutdown setting. The observations below come from [issue #1](https://github.com/Eriond/pipower5-guardian/issues/1) and the attached logs.

### Marketplace migration

[Adding the repository by link](https://github.com/Eriond/pipower5-guardian/issues/1#issuecomment-8093839180) offered 1.0.1. Marketplace showed the manual 1.0.0 installation as **Not installed**. Installing over the existing files caused no conflict. After restart the existing entry, entities and 20% setting remained intact. Marketplace showed Guardian as installed and provided an update entity. This verifies one migration. A fresh install and a subsequent Marketplace update were not tested in this report.

### Discharge and recovery

| Observation | [Morning logs](https://github.com/Eriond/pipower5-guardian/issues/1#issuecomment-8093849496) | [Evening report and logs](https://github.com/Eriond/pipower5-guardian/issues/1#issuecomment-8102560247) |
| --- | --- | --- |
| Guardian | 1.0.0 (manual) | 1.0.1 (Marketplace) |
| Approximate output load | 2 W then 6 W | 6 W then 8 W, including a USB-A tablet |
| Five-second CSV samples | 992, final 83 minutes | 1,481, including time on mains |
| Battery at first CSV sample with request 3 | 6.532 V, 55% | 6.560 V, 27% |
| Time from request event to host power-off initiation | 5 s | 5 s |
| Time from request event to first failed ping | 47 s | 37 s |

Both runs triggered [firmware request 3 (low battery voltage)](https://github.com/sunfounder/spc/blob/3581063092fe669e7a5538f4a4dc67e9b766863c/spc/spc.py#L13-L16). Basile reported clean shutdown and automatic startup when external power returned in both cases. Both boot logs show a clean data partition. A failed ping indicates loss of network reachability, not the exact instant of output cutoff.

### What the readings establish

- In the morning, two load increases coincided with jumps from 71% to 82% and 76% to 87% while voltage fell. The logged percentage never reached the 30% warning level.
- In the evening, the battery sensor changed from 31% to 30% at 20:08:29.882 (UTC+02:00). Request 3 followed about 175 seconds later. This measures the interval from threshold crossing, not notification delivery.
- The output reading increased when the tablet was connected. Treat output power as the combined load on this setup when other devices draw power from the board.
- Neither run exercised shutdown at 20%. The two voltages are samples under load on one battery setup. They do not establish a universal cutoff, a calibrated state-of-charge curve or the cause of the percentage jumps. Guardian 1.0.1 uses the same protection logic as 1.0.0.
