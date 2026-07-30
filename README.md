# Photocatalytic Dye Removal Optimization using Deep Neural Networks & Random Forest

Comparative machine learning study evaluating Deep Neural Network (DNN) and Random Forest (RF) models for predicting dye decolorization efficiency using Cu-Ce/SnO₂ nanoparticle photocatalysts — a step toward AI-driven, intelligent wastewater treatment system design.

**Author:** A. Mahendra, Department of Artificial Intelligence & Data Science, Saveetha School of Engineering, SIMATS
**Project Guide:** Dr. M. Sivakumar

## Summary

Water pollution from synthetic dyes (textile, paper, leather industries) is a major environmental concern, as these dyes are often toxic and resistant to conventional treatment. Photocatalytic degradation using Cu-Ce/SnO₂ nanoparticles is a promising solution, but predicting dye removal efficiency across varying experimental conditions (catalyst dosage, dye concentration, pH, contact time, light intensity) is complex due to nonlinear interactions between variables.

This project compares two machine learning approaches — a Deep Neural Network and a Random Forest model — to determine which better predicts dye decolorization efficiency from experimental data, in order to support intelligent, data-driven wastewater treatment design.

**Key Result:** The DNN model achieved **91.10% mean accuracy**, significantly outperforming Random Forest at **81.00%**, a difference confirmed as statistically significant (p = 0.002) via independent-samples t-test. This project and its findings received the **Best Poster Award**.

## Methodology

- Cu-Ce/SnO₂ nanoparticles were synthesized via a sol-gel process and characterized using SEM, XRD, and UV-Vis spectroscopy.
- 500 experimental runs were conducted, varying catalyst dosage, dye concentration, solution pH, contact time, and light intensity, with dye decolorization efficiency (%) as the response variable.
- Data was preprocessed (label encoding for categorical variables, standard scaling for numeric features) and split 80:20 into training and testing sets.
- **DNN**: built with TensorFlow/Keras — multiple hidden layers with ReLU activation, linear output layer, trained using the Adam optimizer (learning rate 0.01) with mean squared error (MSE) as the loss function.
- **Random Forest**: built with Scikit-learn — ensemble of decision trees, with `n_estimators` and `max_depth` tuned via grid search cross-validation.
- Both models were evaluated on accuracy, R² score, mean absolute error (MAE), and mean squared error (MSE).
- Statistical validation was performed in SPSS using an independent-samples t-test.

## Results

**Accuracy Comparison**

| Model | Mean Accuracy | Standard Deviation |
|---|---|---|
| Deep Neural Network (DNN) | 91.10% | 6.51% (Table 2) / 6.81% (Fig. 1) |
| Random Forest (RF) | 81.00% | 5.74% (Table 2) / 5.73% (Fig. 1) |

**Independent Samples T-Test**

| Metric | Value |
|---|---|
| Mean Difference | 10.10% (0.10100) |
| Standard Error Difference | 2.742% (0.02742) |
| t-value | 3.683 |
| df | 18 |
| Significance (2-tailed) | **p = 0.002** |
| 95% Confidence Interval | 4.34% – 15.86% |

The DNN outperformed Random Forest with a statistically significant margin (p < 0.05), confirming the result is not due to random variation.

![Accuracy Comparison](results/accuracy_comparison_chart.png)
*Bar graph comparing mean accuracy of DNN (91.10%) vs. Random Forest (81.00%), with error bars representing ±2 SD.*

## Discussion

The DNN's superior performance is attributed to its deep layered architecture, which is better equipped to model the complex, nonlinear interactions between experimental parameters (catalyst dosage, dye concentration, pH, contact time, light intensity) through backpropagation across multiple hidden layers. Random Forest, while robust and interpretable as an ensemble of decision trees, showed comparatively limited capability in capturing these nonlinear patterns in this dataset.

Cu-Ce/SnO₂ nanoparticles offer strong photocatalytic potential due to enhanced charge separation, increased surface area, and reduced electron-hole pair recombination — but realizing that potential in practice requires a reliable predictive tool for process optimization. The results support DNN as a more accurate and adaptable method for this purpose, with potential applications in real-time treatment systems and IoT-based monitoring in future work.

## Conclusion

Deep Neural Networks provide a highly accurate and statistically validated approach (91.10% accuracy, p = 0.002) for predicting dye decolorization efficiency using Cu-Ce/SnO₂ photocatalysts, outperforming Random Forest (81.00%). This demonstrates DNN's suitability for environmental modeling tasks involving complex, nonlinear parameter interactions, and supports the integration of deep learning into intelligent, data-driven wastewater treatment system design. Future work may explore hybrid AI models and real-time prediction frameworks for industrial-scale implementation.

## Repository Structure

```
photocatalytic-dye-removal-optimization/
├── notebooks/
│   └── dye_removal_dnn_rf.ipynb       # DNN & Random Forest model code
├── report/
│   └── Photocatalytic_Dye_Removal_Report.pdf   # Full project report
├── results/
│   ├── accuracy_comparison_chart.png   # Fig. 1 bar graph
│   ├── model_accuracy_table.png        # Per-run accuracy values (Table 1)
│   └── statistical_test_results.png    # Group statistics & t-test (Tables 2–3)
└── README.md
```

## Tools & Technologies

Python · TensorFlow/Keras · Scikit-learn · Pandas · NumPy · SPSS

## How to Run

1. Clone this repository
2. Open `notebooks/dye_removal_dnn_rf.ipynb` in Jupyter or Google Colab
3. See `report/` for the full write-up, including detailed methodology, statistical analysis, and discussion

---

**Recognition:** Best Poster Award for presenting this research.
