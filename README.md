# Petri dish simulation (Python)

A virtual petri dish on a 200 × 200 grid where microbes are born, eat, move, reproduce by division, mutate and die, among static food sources. Made in 2021 for the Python course of my master's degree.

![Simulation](docs/end-result.png)

## Highlights

- Designed first in UML (Visual Paradigm), then built on an MVC architecture
- Strategy pattern for the microbe behaviors (birth, death, eating, moving, reproducing), which also lets microbes mutate at reproduction
- Builders and registries create pawns (microbes, plants) and their properties from JSON simulation configs
- Simulations can be stored in MongoDB and replayed
- Tested with pytest, partly test-driven, with the tests run by GitHub Actions on every push and pull request
- Tkinter interface

![Strategy pattern for the behaviors](docs/behaviors.png)

## Run it

```bash
pip install pymongo mysql-connector-python
python main.py
```

MongoDB is only needed to store and replay simulations. Sample configurations live in `conf/simconfs`.

## Tests

```bash
pip install pytest
pytest
```
