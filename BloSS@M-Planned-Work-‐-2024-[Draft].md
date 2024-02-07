# BloSS🌺M DHS Remaining Work Items

## BloSS🌺M ATO Process

Before ATO can be demonstrated fully:

- BloSS🌺M fully deployed
    - BloSS🌺M IaC deployment documented and reproducible (Nikita/Dmitry, est. 1-2 workdays)
        - Create page on Wiki
        - Currently running into issue (Dmitry)
    - BloSS🌺M dashboard + lambda adapted to handle multiple chaincodes/channels (Selena/Nikita, est. 1 workday)
        - Very easy change
        - Selena drives, Nikita offers support
    - BloSS🌺M chaincode rewrite (Josh)
        - ATO chaincode implementation has been completed, main BloSS@M chaincode needs to be reimplemented in Java to match NGAC features
    - BloSS🌺M chaincode deployed (All hands + DHS, est. 2-3 workdays)
- BloSS🌺M ATO Automation
    - Flesh out ATO process document
    - To be completed by both DHS and NIST:
        - Control set in OSCAL
        - SSP in OSCAL
        - AP/AR/POAM reported in OSCAL (can be scripted on our side?)

- Stretch BloSS🌺M goals (Nice-to-have):
    - Chaincode identity management lambda + dashboard (Dmitry/Selena)
    - Makes generating identities much easier
    - Automating the at-deployment and post-deployment chaincode configuration
- BloSS🌺M Blockchain Localized testing [optional goal: Improve model stability]
    - Configure docker/rancher container with Fabric 2.2 (All local to developer's machine)
    - Connect the Blockchain API to the container
    - Exercise the API methods against container

<style>
.grid .tick {
  stroke: lightgrey;
  opacity: 0.3;
  shape-rendering: crispEdges;
}
.grid path {
  stroke-width: 0;
}

#tag {
  color: white;
  background: #fa283d;
  width: 150px;
  position: absolute;
  display: none;
  padding: 3px 6px;
  margin-left: -80px;
  font-size: 11px;
}

#tag:before {
  border: solid transparent;
  content: ' ';
  height: 0;
  left: 50%;
  margin-left: -5px;
  position: absolute;
  width: 0;
  border-width: 10px;
  border-bottom-color: #fa283d;
  top: -20px;
}
.taskText {
  fill: babyblue;
  text-anchor: middle;
}
.taskTextOutsideRight {
  fill: black;
  text-anchor: start;
}
.taskTextOutsideLeft {
  fill: black;
  text-anchor: end;
}
</style>

```mermaid

gantt

dateFormat  YYYY-MM-DD
title BloSS🌺M 2024 Preliminary Plans

section UI/UX Interfaces
    Design Admin-Dash UI/UX         :in-progress        uix1,    2024-01-01, 2024-02-18 
    Dashboard Multi-Channel         :crit               uix2,    after uix1, 2w

section Lambda Interfaces
    Extend Admin-UI Lambda          :                   li1,     after uix2, 2w
    Extend API Dash Lambd           :                   li2,     after li1,  2w

section Automated AWS Deployment
    Adjust Terraform Configuration  :active             aad1,   2024-02-12, 2w

section Technical Documentation
    Blockchain Deployment Notes     : active            td1,    2024-02-06, 2024-03-01
    IaC Deployment WiKi             :                   td2,    2024-02-18, 1w

section General Documentation
    BloSS🌺M Project WiKi           : done              gd0,    2024-01-18, 1w
    2023 Deployment Notes           : active            gd1,    2024-2-6, 1w

```
