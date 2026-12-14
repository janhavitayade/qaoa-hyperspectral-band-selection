# When does QAOA help hyperspectral band selection?

Interactive project page for a controlled benchmark of quantum optimization (QAOA) for hyperspectral band selection, run on IBM Quantum hardware (`ibm_kingston`), on the Indian Pines, Salinas and Pavia University scenes.

The page explains hyperspectral imaging and the three scenes (locations, classes, ground truth), and presents the results interactively: accuracy for every selector and all eight classifiers, class-wise accuracy, random vs spatial splits, selected bands, decoders, noise on hardware, time, scaling and cost, plus every result table from the notebooks.

**Authors:** Janhavi Tayade, Aparna Halbe, Sunil Bhirud, Asim Shah, Vinayak Bhatia (Sardar Patel Institute of Technology, Mumbai; COEP Technological University, Pune). Manuscript under review.

## Files
- `index.html` – the page
- `results.js` – all result data shown on the page
- `ipdata.js` – Indian Pines labels and class-mean spectra for the spectrum explorer
- `img/` – scene images, ground-truth and classification maps, and the Indian Pines band atlas

## Data credits
Hyperspectral scenes: Grupo de Inteligencia Computacional, University of the Basque Country ("Hyperspectral Remote Sensing Scenes"); Indian Pines: Baumgardner, Biehl and Landgrebe, Purdue University Research Repository. Hardware experiments ran through IBM Quantum services; views are the authors' own.
