### 2. `README.md` — Proyecto de Detección de Fraude (`practica_fraude_ec2.py`)

```markdown
# Detección de Fraude Bancario con Random Forest en AWS EC2

Pipeline de clasificación supervisada diseñado para identificar transacciones fraudulentas en un escenario con fuerte desbalance de clases (90% operaciones legítimas frente a 10% fraude), desplegado y probado sobre Ubuntu en AWS EC2.

## Estructura del Flujo
1. **Partición y Escalamiento:** Se divide el dataset en 80% entrenamiento y 20% prueba de forma estratificada para mantener la proporción original de fraudes en ambos conjuntos. El `StandardScaler` se ajusta únicamente sobre los datos de entrenamiento para evitar fuga de información (*data leakage*) hacia el conjunto de validación.
2. **Optimización (`GridSearchCV`):** Se ejecuta una búsqueda en cuadrícula con validación cruzada de 5 pliegues (`cv=5`) sobre un `RandomForestClassifier` configurado con `class_weight='balanced'`, tomando el área bajo la curva ROC (`roc_auc`) como métrica guía.
3. **Serialización (`joblib`):** Se guardan en disco tanto el estimador ganador como el escalador ajustado.

## Ejecución
```bash
python3 practica_fraude_ec2.py
