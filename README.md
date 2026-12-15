# The Silent Disengagement
### Detecting telecom customers who fade away before they leave — lessons for Benin's market

Final project for GCI World 2026 September (Matsuo-Iwasawa Laboratory, University of Tokyo, supported by JICA).

**Author:** Don-Précieux KOUSSEDOH — L1 Artificial Intelligence student at IFRI, Benin. Kaggle Python certificate (17 September 2026).

**Problem:** Telecom customers rarely leave suddenly. Usage drops, the handset ages, and they almost never call customer care — then they churn.

**Data:** 100,000 customers (Client.csv + Record.csv, merged on Customer_ID).

**Model:** HistGradientBoostingClassifier — AUC 0.692, accuracy 63.7%. The top 20% highest-risk customers churn at 72.7%.

**Recommendation:** Target the highest-risk segment early with a handset-renewal / data offer paid via mobile money. Even saving 10% of expected leavers is profitable under the stated assumptions.

**Files:** notebook (.ipynb) + presentation (PDF, 15 slides).
