<h1 align="center">Iker Zurutuza Basauri</h1>

<p align="center">
  Researcher at <b>Euskal Herriko Unibertsitatea (EHU)</b> · Dept. Org. Inorg. Chem. / Biofisika Institute<br>
  Machine learning for food science and fermentation
</p>

<p align="center">
  <a href="https://reki011.github.io/foodif-ptml-web/"><img alt="Live demo" src="https://img.shields.io/badge/live%20demo-FOODIF.PTML-2f7d16?style=for-the-badge"></a>
  <a href="mailto:iker.zurutuza@ehu.eus"><img alt="Email" src="https://img.shields.io/badge/email-iker.zurutuza%40ehu.eus-064238?style=for-the-badge"></a>
</p>

---

## About

I build predictive models that help choose which **microorganism strain** works best with which **food**, so that fermentation experiments can start from data instead of trial and error.
My work combines perturbation-theory machine learning (PTML), cheminformatics and web tools that researchers can use without installing anything.

## Featured project

### [FOODIF.PTML](https://reki011.github.io/foodif-ptml-web/) · fermentation predictor

A web tool for the **Speedy Ferm Hub** consortium that predicts whether a food matrix and a strain form a successful fermentation pair.

- **Model:** random forest that runs entirely in the browser (compared against an ANN and an LDA).
- **Database:** 8,159 foods and 2,557 strains; PSA and LogP of the added compounds computed from PubChem.
- **Honest validation:** besides the random split (AUC 0.999), I evaluated the models leaving out whole foods, species, food categories and organism types. Performance drops with new groups (AUC 0.97 for new foods), and the page flags every estimated input in a reliability box.

[**Open the web**](https://reki011.github.io/foodif-ptml-web/)

## What I work with

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)

PTML · random forests · neural networks · LDA · leave-group-out validation · ChEMBL and PubChem data

## Collaborators

Sonia Arrasate Gil · Humberto González Díaz · Andrea Ruiz Escudero

---

<p align="center"><sub>Contact: iker.zurutuza@ehu.eus · humberto.gonzalezdiaz@ehu.eus</sub></p>
