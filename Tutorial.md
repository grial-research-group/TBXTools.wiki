This tutorial showcases in detail all the functionalities implemented in `TBXTools`. For a short introduction you can check [Getting started](https://github.com/gon-zalo/TBXTools/wiki/Getting-started).

The tutorial is divided in four sections, each for one of the classes that users need to interact with, and a *Datasets* section that goes over the `datasets` module. The `Extractor` and `Methodology` classes go hand in hand, whereas `Results` handles the postprocessing of candidate terms once the extraction has been executed.

**Code example using the statistical methodology class:**
```python
from TBXTools import Extractor
from TBXTools.methodology import StatisticalMethodology

methodology = StatisticalMethodology(nmin=2, nmax=3) 

extractor = Extractor(
  methodology=methodology,
  project_name="wiki",
  corpus="wikipedia-mental-health.txt",
  language="en"
)

results = extractor.extract()
```

**Table of contents:**

- [Extractor](https://github.com/gon-zalo/TBXTools/wiki/Extractor)
- [Methodology](https://github.com/gon-zalo/TBXTools/wiki/Methodology)
    - [Statistical](https://github.com/gon-zalo/TBXTools/wiki/Methodology#statistical-terminology-extraction)
    - [Linguistic](https://github.com/gon-zalo/TBXTools/wiki/Methodology#linguistic-terminology-extraction)
    - [BERT-based](https://github.com/gon-zalo/TBXTools/wiki/Methodology#bert-based-extraction)
- [Results](https://github.com/gon-zalo/TBXTools/wiki/Results)
- [Datasets](https://github.com/gon-zalo/TBXTools/wiki/Datasets)

---

> ### Data  
> To ensure full reproducibility, all code snippets, frequency counts, and step-by-step postprocessing output logs shown throughout the tutorial are generated using a a mental health corpus compiled from the Wikipedia [Mental health](https://en.wikipedia.org/wiki/Category:Mental_health) category, and a external list of terms compiled from [IATE](https://iate.europa.eu/home), from the *health* domain.
>
> If you wish to replicate the exact results step-by-step, or take a detailed look into the data, you can download it directly from our repository:
> * **Sample corpus**: [`wikipedia-mental-health.txt`](https://github.com/gon-zalo/TBXTools/tutorial/wikipedia-mental-health.txt)
> * **Reference terms**: [`iate-terms-medicine-en.txt`](https://github.com/gon-zalo/TBXTools/tutorial/wiki-terms-medicine-en.txt)
> * **TSR terms**: [`tsr-terms.txt`](https://github.com/gon-zalo/TBXTools/tutorial/wiki-tsr-terms.txt)