# RiskLens

A web prototype that supports workplace safety decisions. It turns site observations into a rated risk register and an action plan.

**Live demo:** https://kayabey23.github.io/risklens/

## Background

RiskLens began as an occupational safety project by a three-person team at Istanbul Technical University. The team surveyed two laboratories, the ITU Cavitation Tunnel and the Ata Nutku Ship Model Testing Laboratory, and classified hazards from 67 site photographs. One problem stood out: people who work alone may not get help in time after an accident.

## Features

- **Risk analysis:** describe a workplace or select observed conditions. Rules match them to 12 hazard types.
- **Risk register and 5×5 matrix:** adjustable likelihood and severity ratings, each with a recommended control. Exports to CSV.
- **Investment optimizer:** finds the optional improvements with the highest total benefit within a budget
- **Domino effect:** shows how a barrier can interrupt an escalating chain of events
- **Emergency digital twin:** simulates a zone violation and a worker fall
- **Action plan:** actions ordered by risk level, ready to print or save as PDF

## Status and limits

- This is a prototype, not a certified safety system. A competent person must verify every result.
- Screening is rule-based. Uploaded photos are previewed but not interpreted.
- The digital twin uses simulated events. No camera or machine is connected.
- Benefit values in the optimizer are illustrative.
- All processing happens in the browser. No data is sent anywhere.

## Run it locally

Download `index.html` and open it in a browser. There is nothing to install.
