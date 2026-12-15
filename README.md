# Andrés Felipe Cardona-Mendoza

**Applied AI Scientist · Biomedical Imaging & Machine Learning**  
Bogotá, Colombia · [LinkedIn](https://www.linkedin.com/in/andr%C3%A9s-felipe-cardona-mendoza-b44a1b180/) · [ORCID](https://orcid.org/0000-0002-6697-5471) · [Publications](https://produccioncientifica.usal.es/investigadores/990246/publicaciones?lang=en)

I’m a biomedical researcher and educator working on AI for cervical cytology and computational pathology. I co-founded [SavIA Lab](https://github.com/SavIA-Lab) at Universidad El Bosque and am a PhD candidate in Computer Engineering at the University of Salamanca.

My research focuses on whole-slide imaging (WSI), multiple instance learning (MIL) and model evaluation. **When an encoder groups image patches together, how much of that similarity comes from cell morphology and how much comes from the slide they share?**

## Selected work

| Project | My contribution |
| --- | --- |
| [PatologIA 3D](https://github.com/SavIA-Lab/project-patologia-ia) | I designed and led development of a bilingual interactive lab where learners explore how image quality, sampling and decision thresholds affect a simulated workflow. [Try it in English](https://savia-lab.github.io/project-patologia-ia/?lang=en) · [Español](https://savia-lab.github.io/project-patologia-ia/?lang=es) |
| [Cervical cytology dataset](https://doi.org/10.71636/G7S3-1N94) | I’m the first author of a dataset of expert-reviewed image patches from conventional Pap smears in Colombia. The workflow combines manual annotation in QuPath, automated extraction and expert review. |
| [Cell detection with YOLO11](https://doi.org/10.3390/app16094464) | I contributed to study design, methodology, data curation, formal analysis and validation. We compared four training strategies across 11,661 patches containing 15,654 annotated cells. |

## Why we split the data by patient

A single slide can yield thousands of patches. If samples from the same patient appear in both training and testing, a model can exploit similarities specific to that patient. In our [YOLO11 study](https://www.mdpi.com/2076-3417/16/9/4464), we kept each patient in a single partition. The results describe cell detection in patches. Evaluating whole slides from other institutions is a separate research question.

## Teaching and collaboration

I teach machine learning and deep learning, mentor student researchers and build interactive tools for exploring AI in digital pathology.

I’m interested in senior applied science and technical leadership opportunities in healthcare AI, particularly in medical imaging and model evaluation. [Connect with me on LinkedIn](https://www.linkedin.com/in/andr%C3%A9s-felipe-cardona-mendoza-b44a1b180/).
