# norxs Technology LLC

norxs develops hardware and software for safety-critical systems: power electronics, embedded
control, functional safety and automotive cybersecurity. One team takes a product from the
hazard analysis through design and test to the evidence that an assessor needs.

## Fields of work

* **Functional safety:** ISO 26262 and IEC 61508, from the hazard analysis to the safety case
* **Automotive cybersecurity:** threat analysis and risk assessment per ISO/SAE 21434, UN R155 and R156
* **Embedded software:** motor control, power distribution, zonal and service-oriented vehicle architectures
* **Power electronics:** traction inverters, on-board chargers and battery management, from the schematic to verification on the bench

Standards we work with: `ISO 26262` `IEC 61508` `ISO 21448` `ISO/SAE 21434` `UN R155 / R156` `ASPICE`

## Published source

Reference implementations for a zonal vehicle architecture. Every repository states what has been
tested, how, and what an integrator still has to add.

| Repository | Content |
|---|---|
| [zonal-zero-trust-auth](https://github.com/norxs-tech/zonal-zero-trust-auth) | Authentication of zone ECUs at a zonal gateway, by challenge and response |
| [tsn-zonal-backbone](https://github.com/norxs-tech/tsn-zonal-backbone) | Configuration and supervision of a TSN switch: delay bounds, clock, redundant paths, safe state |
| [automotive-idps-agent](https://github.com/norxs-tech/automotive-idps-agent) | Intrusion detection and prevention for SOME/IP, as a monitor or in line |
| [autosar-soa-gateway](https://github.com/norxs-tech/autosar-soa-gateway) | Gateway between a perception computer and the safety controller, with access control and sensor health arbitration |
| [safety-supervisor](https://github.com/norxs-tech/safety-supervisor) | Supervisor on the Cortex-M7 that keeps driving commands inside a physical envelope |
| [sotif-plausibility-gate](https://github.com/norxs-tech/sotif-plausibility-gate) | Plausibility check of driving commands (ISO 21448), post-quantum and V2X extensions |

The source can be read and evaluated under the
[norxs Reference Implementation License](https://www.norxs.com/licensing). Use in a product
requires a separate licence.

## Security reports

Please send reports to [contact@norxs.com](mailto:contact@norxs.com) with `[SECURITY]` in the
subject, and do not open a public issue. The file `SECURITY.md` of each repository states the
times for the answer and the fix.

---

**norxs Technology LLC** | Wyoming, USA
[www.norxs.com](https://www.norxs.com/) · [contact@norxs.com](mailto:contact@norxs.com)
