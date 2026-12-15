# Andrés Felipe Cardona-Mendoza

**Applied AI Scientist · PhD Candidate in Computer Engineering, University of Salamanca (USAL)**

Bogotá, Colombia · [LinkedIn](https://www.linkedin.com/in/andr%C3%A9s-felipe-cardona-mendoza-b44a1b180/) · [ORCID](https://orcid.org/0000-0002-6697-5471) · [Publications](https://produccioncientifica.usal.es/investigadores/990246/publicaciones?lang=en)

I build software and machine learning pipelines for medical imaging, with a focus on computer vision, whole-slide imaging (WSI) and multiple instance learning (MIL). My doctoral research investigates how well foundation models capture cell morphology in cervical cytology.

I co-founded [SavIA Lab](https://github.com/SavIA-Lab) at Universidad El Bosque. My training in biomedical sciences and immunology informs how I design datasets, define prediction tasks and evaluate models with clinical collaborators.

## Selected projects

### [SavIA for QuPath](https://github.com/SavIA-Lab/savia-qupath-catalog) · Object detection datasets from whole-slide images

I created SavIA for QuPath to turn slide annotations into object detection datasets. I designed the export workflow and wrote the Groovy code that groups annotations, extracts patches and converts bounding boxes to normalized YOLO coordinates. Santiago Lugo integrated my implementation into a native QuPath extension during his internship.

The extension supports custom project classes and a 34-class cervical cytology preset. It keeps class IDs consistent across slides and generates visual previews so teams can inspect labels before training.

[Installation guide](https://github.com/SavIA-Lab/savia-qupath-catalog#installation) · [Source code](https://github.com/SavIA-Lab/int-software-qupath-extension) · [Export engine](https://github.com/SavIA-Lab/int-software-qupath-extension/blob/main/src/main/groovy/qupath/ext/savia/ExportEngine.groovy) · [Releases](https://github.com/SavIA-Lab/int-software-qupath-extension/releases)

### [Cervical cell detection with YOLO11](https://doi.org/10.3390/app16094464)

I contributed to study design, data curation, analysis and validation. We compared four training strategies on 11,661 image patches with 15,654 annotated cells, keeping each patient in a single data partition.

I’m also the first author of the [associated cervical cytology dataset](https://doi.org/10.71636/G7S3-1N94), which includes expert-reviewed image patches from conventional Pap smears in Colombia.

### [PatologIA 3D](https://github.com/SavIA-Lab/project-patologia-ia) · Interactive imaging simulator

I designed and led development of a browser-based simulator that lets users explore how image quality, patch sampling and decision thresholds affect a digital pathology workflow. It runs on synthetic data.

[Launch the simulator](https://savia-lab.github.io/project-patologia-ia/?lang=en) · [Source code](https://github.com/SavIA-Lab/project-patologia-ia)

---

Open to senior applied science and technical leadership roles in healthcare AI. [Contact me on LinkedIn](https://www.linkedin.com/in/andr%C3%A9s-felipe-cardona-mendoza-b44a1b180/).
