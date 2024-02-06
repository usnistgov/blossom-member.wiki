# BloSS🌺M DHS Remaining Work Items

## BloSS🌺M ATO Process

Before ATO can be demonstrated fully:

- BloSS🌺M fully deployed
    - BloSS🌺M IaC deployment documented and reproduceable (Nikita/Dmitry, est. 1-2 workdays)
        - Create page on Wiki
        - Currently running into issue (Dmitry)
    - BloSS🌺M dashboard + lambda adapted to handle multiple chaincodes/channels (Selena/Nikita, est. 1 workday)
        - Very easy change
        - Selena drives, Nikita offers support
    - BloSS🌺M chaincode rewrite (Josh)
        - ATO chaincode implementation has been completed, main BloSS@M chaincode needs to be reimplemented in Java to match NGAC features
    - BloSS🌺M chaincode deployed (All hands + DHS, est. 2-3 workdays)
- Stretch goals (Nice-to-have):
    - Chaincode identity management lambda + dashboard (Dmitry/Selena)
        - Makes generating identities much easier
- BloSS🌺M ATO Automation
    - Flesh out ATO process document
    - To be completed by both DHS and NIST:
        - Control set in OSCAL
        - SSP in OSCAL
        - AP/AR/POAM reported in OSCAL (can be scripted on our side?)
- BloSS🌺M Blockchain Localized testing [optional goal: Improve model stability]
    - Configure docker/rancher container with Fabric 2.2 (All local to developer's machine)
    - Connect the Blockchain API to the container
    - Exercise the API methods against container
