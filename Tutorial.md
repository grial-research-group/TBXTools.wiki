This tutorial showcases in detail all the functionalities implemented in `TBXTools`. For a short introduction you can check [Getting started](https://github.com/grial-research-group/TBXTools/wiki/Getting-started).

The tutorial is divided in four sections, each for one of the classes that users need to interact with, and a *Datasets* section that goes over the `datasets` module. The `Extractor` and `Methodology` classes go hand in hand, whereas `Results` handles the postprocessing of candidate terms once the extraction has been executed. We recommend users read it in the intended order the first time, although it also serves as documentation for future reference.

**Table of contents:**

1. [Extractor](https://github.com/grial-research-group/TBXTools/wiki/Extractor)
2. [Methodology](https://github.com/grial-research-group/TBXTools/wiki/Methodology)
    - [Statistical](https://github.com/grial-research-group/TBXTools/wiki/Methodology#statistical-terminology-extraction)
    - [Linguistic](https://github.com/grial-research-group/TBXTools/wiki/Methodology#linguistic-terminology-extraction)
    - [BERT-based](https://github.com/grial-research-group/TBXTools/wiki/Methodology#bert-based-extraction)
3. [Results](https://github.com/grial-research-group/TBXTools/wiki/Results)
4. [Datasets](https://github.com/grial-research-group/TBXTools/wiki/Datasets)

<!-- **Code example using the statistical methodology class:**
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
``` -->


---

> ### Data  
> To ensure full reproducibility, all code snippets, frequency counts, and step-by-step postprocessing output logs shown throughout the tutorial are generated using a a mental health corpus compiled from the Wikipedia [Mental health](https://en.wikipedia.org/wiki/Category:Mental_health) category, and a external list of terms compiled from [IATE](https://iate.europa.eu/home), from the *health* domain.
>
> If you wish to replicate the exact results step-by-step, or take a detailed look into the data, you can download it directly from our repository:
> * **Sample corpus**: [`wikipedia-mental-health.txt`](https://github.com/grial-research-group/TBXTools/tutorial/wikipedia-mental-health.txt)
> * **Reference terms**: [`iate-terms-medicine-en.txt`](https://github.com/grial-research-group/TBXTools/tutorial/wiki-terms-medicine-en.txt)
> * **TSR terms**: [`tsr-terms.txt`](https://github.com/grial-research-group/TBXTools/tutorial/wiki-tsr-terms.txt)