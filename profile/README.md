# norxs Technology LLC

norxs develops hardware and software for safety-critical systems. One team takes a product from
the hazard analysis through design and test to the evidence that an assessor needs.

## Experience

<!-- capability -->

| Field | Scope |
|---|---|
| [Power electronics](https://www.norxs.com/capability/?tech=power#programmes) | Inverters, on-board chargers and power supplies in silicon, SiC and GaN |
| [Motor drives and motion control](https://www.norxs.com/capability/?tech=drives#programmes) | Field-oriented control, drive electronics and two-axis positioning |
| [Battery systems](https://www.norxs.com/capability/?tech=battery#programmes) | Battery management from single packs to 800 V traction batteries |
| [Vehicle electronics and flight control](https://www.norxs.com/capability/?tech=vehicle#programmes) | Control units, vehicle networks, zonal architecture and vehicle management |
| [Embedded vision and AI](https://www.norxs.com/capability/?tech=vision#programmes) | Detection, tracking and perception on processors and programmable logic |
| [Wireless, positioning and IoT](https://www.norxs.com/capability/?tech=wireless#programmes) | Sub-1 GHz and Bluetooth links, gateways and indoor positioning |
| [Energy management](https://www.norxs.com/capability/?tech=energy#programmes) | Microgrids, storage, smart metering and peak shaving |
| [Measurement and biosignals](https://www.norxs.com/capability/?tech=measurement#programmes) | Precision acquisition, biosignal front ends and condition monitoring |
| [Functional safety and cybersecurity](https://www.norxs.com/capability/?tech=safety#programmes) | Independent protection, safety supervisors, intrusion detection and the evidence behind them |
| [Secure IT and OT infrastructure](https://www.norxs.com/capability/?tech=infrastructure#programmes) | On-premises servers, network monitoring and administration tools |

<!-- /capability -->

Completed programmes in every field: [www.norxs.com/capability](https://www.norxs.com/capability/)

## Published source

The [Zonal E/E reference stack](https://www.norxs.com/capability/zonal): six components for a zonal
vehicle architecture on processors such as the NXP S32G.

![Where the repositories apply between perception computer, zone ECUs and chassis](https://raw.githubusercontent.com/norxs-tech/.github/main/profile/overview.svg)

| Repository | Evidence |
|---|---|
| [zonal-zero-trust-auth](https://github.com/norxs-tech/zonal-zero-trust-auth)<br>Authenticates zone ECUs by challenge and response | 129 tests, 100&nbsp;% of the lines covered, MC/DC measured; every threat traced to its test |
| [tsn-zonal-backbone](https://github.com/norxs-tech/tsn-zonal-backbone)<br>Calculates delay bounds and supervises clock, redundant paths and safe state of a TSN switch | 108 tests, 100&nbsp;%, MC/DC measured; bounds confirmed in 8,539 comparisons with a simulated port |
| [automotive-idps-agent](https://github.com/norxs-tech/automotive-idps-agent)<br>Detects and blocks forbidden SOME/IP messages | 65 tests, 99.8&nbsp;%, MC/DC measured; fuzzing and a run on virtual networks with every push |
| [vehicle-soa-gateway](https://github.com/norxs-tech/vehicle-soa-gateway)<br>Connects perception computer and safety controller, with access control and arbitration of the sensor health | 232 tests, 99.9&nbsp;%, MC/DC measured; fuzzing from the message to the command |
| [safety-supervisor](https://github.com/norxs-tech/safety-supervisor)<br>Keeps driving commands inside an envelope of steering angle, yaw rate and acceleration | 18 test groups, 100&nbsp;%, MC/DC measured; every requirement linked with code and test |
| [sotif-plausibility-gate](https://github.com/norxs-tech/sotif-plausibility-gate)<br>Checks driving commands for plausibility (ISO 21448); post-quantum and V2X extensions | 65 tests, 100&nbsp;%, MC/DC measured; safety arbitrator checked in all 896 combinations |

Every repository of the stack also contains its safety and security analyses or the mapping to the
standards, a bill of materials in SPDX format, and a list of the tasks of the integrator.

## Open source

Two tools for any safety project, under the Apache License 2.0:

| Repository | Evidence |
|---|---|
| [safety-tracing-log](https://github.com/norxs-tech/safety-tracing-log)<br>Records every change of safety parameters and safety software; altered records are found | 122 tests on x86-64, 64-bit and 32-bit Arm and a big-endian processor, 100&nbsp;%, MC/DC measured; designed for Regulation (EU) 2023/1230 |
| [evidence-graph](https://github.com/norxs-tech/evidence-graph)<br>Names the safety evidence that a change invalidates | 140 tests on Linux, Windows and macOS, 100&nbsp;%; checks its own evidence with every push |

## Verified releases

Releases are built by GitHub Actions from commits whose checks have passed, and carry a signed
attestation of their origin. To check a download:

```bash
gh attestation verify <archive> --owner norxs-tech
```

## License

The source of the reference stack can be read, compiled and run for evaluation under the
[norxs Reference Implementation License](https://www.norxs.com/licensing). Use in a product
requires a commercial license. safety-tracing-log and evidence-graph are open source under the
Apache License 2.0.

## Contact

| Subject | Contact |
|---|---|
| Programmes, licenses, work products | [contact@norxs.com](mailto:contact@norxs.com) |
| Vulnerability reports, in private | [security@norxs.com](mailto:security@norxs.com), see the [security policy](https://www.norxs.com/security-policy) |

norxs Technology LLC · Wyoming, USA · [www.norxs.com](https://www.norxs.com/)
