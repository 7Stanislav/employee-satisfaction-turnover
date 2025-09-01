# 👥 HR Analytics: Employee Satisfaction & Turnover Prediction / Аналитика HR: прогноз удовлетворённости и увольнений сотрудников

## Description / Описание
**EN:**  
Developed ML models to help HR analytics optimize workforce management.  
The project predicts **employee satisfaction level** (regression) and **probability of turnover** (classification).  
Includes full pipeline from preprocessing to SHAP-based interpretation and business recommendations.  

**RU:**  
Разработаны модели машинного обучения для помощи HR-аналитикам в оптимизации управления персоналом.  
Проект решает две задачи: прогноз **уровня удовлетворённости сотрудника** (регрессия) и **вероятности его увольнения** (классификация).  
Реализован полный цикл от предобработки до интерпретации признаков через **SHAP** и бизнес-рекомендаций.  

---

## Data & Features / Данные и признаки
**EN:**  
- Employee characteristics, job information, satisfaction scores.  
- Target 1: satisfaction level (numeric).  
- Target 2: turnover (binary).  

**RU:**  
- Характеристики сотрудников, сведения о работе, показатели удовлетворённости.  
- Цель 1: уровень удовлетворённости (числовой).  
- Цель 2: увольнение (бинарная).  

---

## Methodology / Методология
**EN:**  
1. Preprocessing: imputing missing values, OneHotEncoding, scaling numeric features.  
2. Models: Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, Ridge.  
3. Hyperparameter tuning with GridSearch.  
4. Evaluation: Accuracy, F1-score, ROC-AUC.  
5. Interpretability: SHAP analysis for key factors.  

**RU:**  
1. Предобработка: импутация пропусков, OneHotEncoding, масштабирование числовых признаков.  
2. Модели: Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, Ridge.  
3. Подбор гиперпараметров (GridSearch).  
4. Метрики: Accuracy, F1-score, ROC-AUC.  
5. Интерпретация: анализ факторов через **SHAP**.  

---

## Key Findings / Ключевые выводы
**EN:**  
- Ensemble models (Random Forest, Gradient Boosting) gave the best performance.  
- SHAP identified key drivers of both satisfaction and turnover.  
- Pipelines ensured robust preprocessing and reproducibility.  

**RU:**  
- Ансамбли (Random Forest, Gradient Boosting) показали наилучшее качество.  
- **SHAP** выявил ключевые факторы удовлетворённости и увольнения.  
- Использование пайплайнов обеспечило стабильность и воспроизводимость.  

---

## Tech Stack / Технологии
- Python, NumPy, Pandas  
- scikit-learn (Pipelines, GridSearch, Logistic Regression, DecisionTree, RandomForest, GradientBoosting, Ridge)  
- SHAP  
- Matplotlib, Seaborn  
- Jupyter Notebook  

---

## How to Run / Как запустить
**EN:**  
1. Clone the repo  
   ```bash
   git clone https://github.com/7Stanislav/customer-satisfaction-turnover
   cd customer-satisfaction-turnover
   ```
2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
3. Open `project.ipynb` in Jupyter Notebook/Lab and run all cells.  

**RU:**  
1. Клонируйте репозиторий  
   ```bash
   git clone https://github.com/7Stanislav/customer-satisfaction-turnover
   cd customer-satisfaction-turnover
   ```
2. Установите зависимости  
   ```bash
   pip install -r requirements.txt
   ```
3. Откройте `project.ipynb` в Jupyter Notebook/Lab и выполните все ячейки.