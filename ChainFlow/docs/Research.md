# Discovery notes

Desk research and design hypotheses. No interviews or usability-study results are claimed.

| Reference | Pattern considered | ChainFlow decision |
|---|---|---|
| [SAP Control Tower](https://assets.dm.ux.sap.com/webinars/mea-sap-services-emea-south-intelligent-enterprise/pdfs/20210907_supplychain_resilience.pdf) | Exceptions and operational KPIs | Keep high priority alerts beside inventory value |
| [Oracle Purchasing](https://www.oracle.com/in/a/ocom/docs/fusion-apps-suite-product-overview.pdf#page=43) | Purchasing controls across the procure-to-pay process | Show order amount and budget before approval |
| [Blue Yonder](https://blueyonder.com/solutions/supply-chain-command-center) | Visibility across shipments | Put route, carrier and timeline on one screen |

## Personas and tasks
- Ananya, supply chain manager, needs to recover a shortfall before the next dispatch. Alerts → Inventory → Delhi → CF-101 → transfer from Mumbai → check balance.
- Kabir, procurement officer using the Manager view, checks reliability and cost. Suppliers → rating and delivery rate → Procurement → open order → review budget → approve or return.
- Meera, administrator, needs to separate purchasing and supplier responsibilities. Admin login → Settings → add user → assign role.
- Ravi, supplier, checks delivery progress. Supplier login → Procurement → order status → Logistics.

## Information architecture
Entry includes sign-in, recovery and the guided tour. Operations groups overview, supplier records, purchase orders, warehouse stock and transport. Analysis connects costs and reports. Management covers alerts, document versions, profile, preferences and team access.

## Suggested checks
Observe whether a first-time user can identify the low-stock site, transfer eight units in the correct direction, and confirm both balances. Ask them to explain how an acknowledged alert differs from replenished stock. Test finding an approval on a 375 px screen.
