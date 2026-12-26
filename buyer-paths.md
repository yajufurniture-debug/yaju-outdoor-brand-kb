# Buyer paths and entry points

| Buyer type | Pain point addressed | Space page | Quotation entry |
|---|---|---|---|
| Hotels & resorts | Room-by-room furniture schedule, terrace depth, cushion spares | /spaces/hotel/ | /quote/?buyer=hotel |
| Contractors & project teams | Turn a plan or BOQ into a model list | /spaces/contractors/ | /quote/?buyer=contractor |
| Dealers & retailers | Showroom samples vs opening stock vs replenishment | /spaces/dealers/ | /quote/?buyer=dealer |
| Importers & distributors | Mixed-container carton schedule and freight comparison | /spaces/trade/ | /quote/?buyer=trade |
| Restaurants & cafes | Covers-driven specs, cleaning rotas, stacking storage | /spaces/restaurant/ | /quote/?buyer=restaurant |
| Pool deck projects | Guest-flow sizing, chlorinated/salt exposure, wheels & stacking | /spaces/pool/ | /quote/?buyer=hotel |

The `?buyer=` parameter pre-selects the buyer type in the inquiry form and fires a
`buyer_path_select` GA4 event. See `seo-implementation.md` for the full event map.
