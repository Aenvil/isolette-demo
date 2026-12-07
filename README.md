# Isolette thermostat — a Jig demo project

A worked example for [Jig](https://github.com/Aenvil), the requirements and modelling app: the
thermostat of an infant isolette, from the context it works in down to its state machines and
timing.

It restates Appendix A, *Isolette Thermostat Example*, of the FAA *Requirements Engineering
Management Handbook* (DOT/FAA/AR-08/32, 2009) in its own words. The handbook is a source, not a
standard, and the project claims conformance to nothing.

## What is in it

- **Context studies** — what is learnt about the nurse and the infant, who are studied, not
  designed.
- **Requirements** — the isolette's system requirements and the thermostat's, each with its origin
  (a study result, the handbook, a parent requirement or the design element that called for it) and
  a verification case.
- **The model**, one decomposition from top to bottom:
  1. *Isolette context* — the isolette, the nurse and the infant;
  2. *Isolette* — its architecture: operator interface, thermostat, temperature sensor, heat source
     and the air;
  3. *Thermostat*, *Regulate Temperature*, *Monitor Temperature* — functional flow block diagrams;
  4. *Regulator modes*, *Monitor modes*, *Heat control timing*, *Alarm timing* — behavioural
     diagrams.
- **The dictionary** — the words the requirements and the model use. One, *hysteresis*, is left
  undefined on purpose, and an issue asks for it.

## Opening it

In Jig, choose **Open the demo…** on the start screen: Jig clones this repository, at the tag that
matches its own version, into a folder you pick. Or clone it yourself and use **File › Open…**.

## Tags

`jig-v<version>` marks the commit a Jig release opens — the demo in that release's project format.
A newer Jig can open an older demo (it migrates it); an older Jig refuses a newer one.

## Contributing

Found something wrong — a requirement that does not follow from the handbook, a flow in the wrong
order, a word without a definition? Open an issue, or fix it in Jig and send a pull request. Edit
the project in Jig rather than by hand: Jig keeps the files consistent with each other.
