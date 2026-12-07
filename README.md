# Isolette thermostat — a Jig demo project

A worked example for [Jig](https://github.com/Aenvil), the requirements and modelling app: the
thermostat of an infant isolette, from the context it works in down to its state machines and
timing.

It restates Appendix A, *Isolette Thermostat Example*, of the FAA *Requirements Engineering
Management Handbook* (DOT/FAA/AR-08/32, June 2009; D. L. Lempia and S. P. Miller):
<https://www.faa.gov/sites/faa.gov/files/aircraft/air_cert/design_approvals/air_software/AR-08-32.pdf>.

Restated, not copied: every title, statement and procedure is in the project's own words, and each
requirement names the handbook section it comes from in its *Handbook ref* attribute. The handbook
is cited as a source, not as a standard, and the project claims conformance to nothing.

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

## What it reports, on purpose

The demo is not finished, and it shows that rather than hiding it: there is no suppression, nothing
is in draw mode, and Finalise reports it *not finalised*.

- **Detect Regulator Failure** and **Detect Monitor Failure** — the handbook leaves detecting a
  failure to the design of the thermostat (A.5.1.4, A.5.2.4). So nothing traces to them (RQ-14),
  nothing hosts them (AL-1), and nothing refines them (VC-15). The note beside each says why.
- **hysteresis** — the one term the dictionary leaves undefined, so the Ontology Problems tab and the
  dictionary compile have something to show.
- **The issue about T11** — *Define hysteresis, or reword T11*, in Project › Issues. An issue is
  conversation about the model, not a claim in it: it adds no finding.

## Opening it

In Jig, choose **Open the demo…** on the start screen: Jig clones the latest of this repository into
a folder you pick, so you always start from what the community has fixed so far. Or clone it
yourself and use **File › Open…**. Pull to bring in what changed since.

The demo is kept in the project format of the latest Jig. An older Jig refuses a project saved in a
newer format — update Jig if it does.

## Contributing

Found something wrong — a requirement that does not follow from the handbook, a flow in the wrong
order, a word without a definition? Open an issue, or fix it in Jig and send a pull request. Edit
the project in Jig rather than by hand: Jig keeps the files consistent with each other.
