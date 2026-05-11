# OMIE-Charging-Optimizer

Local-first home EV charging control for a Trydan V2C wallbox in Portugal.

The product decides when charging is allowed from household-modeled non-IVA electricity prices. A local Charging Controller owns the charging decision, serves the local UI/API, and keeps charging understandable through Displayed Prices, Charging Windows, Session Costs, and monthly totals.

## Shape

- Local Charging Controller on the home network.
- Shared phone-first web UI for the local browser and packaged Android app.
- GitHub Issues for product and implementation work.
- Single product context across frontend and backend.

## Docs

- [Domain context](./CONTEXT.md)
- [Product notes](./docs/product.md)
- [Architecture notes](./docs/architecture.md)
- [Architecture decisions](./docs/adr/)
- [Agent setup](./docs/agents/)
