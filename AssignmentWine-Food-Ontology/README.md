# Wine and Food Ontology

## Objective
Study the W3C Wine Ontology and create a small food ontology that supports bread recommendations for a selected wine.

## Wine ontology study
The W3C OWL Guide wine example models wines using classes, individuals, properties and restrictions. Wine descriptions include color, body, flavor, sugar, grape variety, producer and region. OWL supports class hierarchies and reasoning over restrictions. This assignment creates a standalone simplified ontology inspired by that example; it does not import the original ontology.

## Class hierarchy
```
Food
  Bread
    Flatbread
    LeavenedBread
  Cheese
  Fruit
Wine
  RedWine
  WhiteWine
```
Object property: `pairsWellWith`, domain Bread, range Wine. Pairings are illustrative manually asserted recommendations, not objectively verified taste preferences.

## Query
Which breads pair well with Cabernet Sauvignon?

In Protégé open `wine_food.owl`, start the HermiT reasoner, open the DL Query tab (Window > Tabs > DL Query), enter:
```
Bread and (pairsWellWith value CabernetSauvignon)
```
Select Instances and execute. Expected: Focaccia, Sourdough.

Other DL queries and expected results:
- `Bread and (pairsWellWith value Chardonnay)` — Baguette, Pita.
- `Bread and (pairsWellWith value PinotNoir)` — Naan.

The included SPARQL query was executed against the saved OWL file using RDFLib; see query_results.txt. Protégé GUI results have not been tested. The query retrieves asserted pairings and uses the subclass hierarchy; it does not predict taste.

## References
- W3C OWL Guide: https://www.w3.org/TR/owl-guide/
- Original Wine Ontology: https://www.w3.org/TR/owl-guide/wine.rdf
- Protégé: https://protege.stanford.edu/
