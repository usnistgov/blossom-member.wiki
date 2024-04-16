# BloSS🌺M DHS Remaining Work Items

## BloSS🌺M ATO Process

Before ATO can be demonstrated fully:

- BloSS@M fully deployed
    - BloSS@M IaC deployment documented and reproducible (Nikita/Dmitry, est. 1-2 workdays)
        - [x] (100% Done) Create page on Wiki (Dmitry)                                                      
        - [x] (100% Done) Currently running into issue (Dmitry)                                             
    - BloSS@M dashboard + lambda adapted to handle multiple chaincodes/channels (Selena/Nikita, est. 1 workday)
        - [x] (100% Done) Very easy change Selena drives, Nikita offers support                             
        - [ ] (50% Done) Testing of the changes post-deployment                                            
    - BloSS@M chaincode rewrite (Josh)
        - [x] (99% Done 1% - BugFixes) ATO chaincode implementation has been completed,                                  
        - [ ] (99% Done - Josh) Main BloSS@M chaincode needs to be reimplemented in Java to match NGAC features   
    - BloSS@M chaincode deployed (All hands + DHS, est. 2-3 workdays) 
  
- BloSS@M ATO Automation
    - Flesh out ATO process document
    - To be completed by both DHS and NIST:
        - [ ] (60% Done) Control set determination in OSCAL   (Selena, Ned, Dmitry, Michaela)          
        - [ ] (30% Done DHS James) (20% Done NIST) SSP OSCAL implementation                                                          
        - [ ] (10% Done) SSP Controls classification                                                       
        - [ ] (0% Done)  Automation-capable controls implementation scripting                             
        - [ ] (0% Done) AP/AR/POAM reported in OSCAL (can be scripted on both sides?)        

- Stretch BloSS@M goals (Nice-to-have):
    - [ ] (0% Done) Chaincode identity management lambda + dashboard (Dmitry/Selena)                      
    - [ ] (0% Done) Simplify making and generating identities.                                            
    - [ ] (0% Done) Automating the at-deployment and post-deployment chaincode configuration              
  
- BloSS@M Blockchain Localized testing [optional goal: Improve model stability]
    - Configure docker/rancher container with Fabric 2.2 (All local to developer's machine)
    - Connect the Blockchain API to the container
    - Exercise the API methods against container

```mermaid
%%{
  init: {
    'theme': 'base',
    'themeVariables': {
      'primaryColor': '#230f23',
      'primaryTextColor': 'yellow',

      'primaryBorderColor': '#0f090f',
      'lineColor': 'green',

      'secondaryColor': 'pink',
      'tertiaryColor': 'grey'
    }
  }
}%%

gantt

dateFormat  YYYY-MM-DD
title BloSS@M 2024 Preliminary Plans

section UI/UX Interfaces
    Design Admin-Dash UI/UX         :active        uix1,    2024-01-01, 2024-02-18 
    Dashboard Multi-Channel         :crit               uix2,    after uix1, 2w

section Lambda Interfaces
    Extend Admin-UI Lambda          :active                   li1,     after uix2, 2w
    Extend API Dash Lambd           :ective                   li2,     after li1,  2w

section Automated AWS Deployment
    Adjust Terraform Configuration  :active             aad1,   2024-02-12, 2w

section Technical Documentation
    Blockchain Deployment Notes     :active             td1,    2024-02-06, 2024-03-01
    IaC Deployment WiKi             :milestone                  td2,    2024-02-18, 1w

section General Documentation
    BloSS@M Project WiKi           :done               gd0,    2024-01-18, 1w
    2023 Deployment Notes           :active             gd1,    2024-02-06, 1w






```
