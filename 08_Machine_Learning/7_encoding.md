# PART 7: Step 4 – Convert Text to Numbers (CRITICAL)

## Why this step is mandatory

Machine Learning models work on **numerical mathematics**:

* addition, multiplication, gradients, distances
* **text has no mathematical meaning**

So before training any model, **all categorical (text) data must be converted into numbers**.

---

## Types of Categorical Data

Categorical data is divided into **two types based on whether order matters**.

---

## 1. Ordinal Categorical Data (ORDERED)

### Definition

Ordinal data has a **natural ranking or order** between categories.

### Examples

* Education Level → School < College < Masters < PhD
* Priority → Low < Medium < High
* Rating → Poor < Average < Good < Excellent
* Size → Small < Medium < Large

Here, **relative position carries meaning**.

---

### Encoding Method: Ordinal Encoding

We assign numbers **according to the order**.

```python
df['Priority'] = df['Priority'].map({
    'Low': 1,
    'Medium': 2,
    'High': 3
})
```

Now the model understands:

* High > Medium > Low

### Why this works

* Preserves order
* Adds meaningful numerical distance
* Correct signal to the model

---

### Why NOT One-Hot Encoding for Ordinal data

One-Hot Encoding **removes order information**, which leads to loss of meaning.

Example (wrong):

```text
Low → 001
Medium → 010
High → 100
```

The model cannot understand ranking from this.

---

### Interview line

> Ordinal variables should be encoded using ordinal encoding because the order contains meaningful information.

---

## 2. Nominal Categorical Data (NO ORDER)

### Definition

Nominal data has **no natural ranking** between categories.

### Examples

* Gender → Male, Female
* City → Delhi, Mumbai, Pune
* Color → Red, Blue, Green
* Department → HR, Tech, Sales

Here, **no category is greater or smaller**.

---

### Encoding Method: One-Hot Encoding

Each category becomes a **separate binary column**.

```python
df = pd.get_dummies(df, drop_first=True)
```

---

### Example

Original column:

```text
City
Delhi
Mumbai
Pune
```

After One-Hot Encoding (drop_first=True):

```text
City_Mumbai   City_Pune
0              0   # Delhi
1              0   # Mumbai
0              1   # Pune
```

---

## Why `drop_first=True` (INTERVIEW FAVORITE)

### Problem: Dummy Variable Trap

If a categorical feature has **k categories**, One-Hot Encoding creates **k columns**.

But:

* Knowing (k-1) columns automatically tells the value of the last one
* This creates **redundant information**

---

### What is Multicollinearity

Multicollinearity means:

* One feature can be predicted from other features
* Linear models struggle to assign stable coefficients
* Leads to unreliable predictions

Example:

```text
City_Delhi + City_Mumbai + City_Pune = 1
```

This is **perfect correlation**.

---

### Solution: Drop one column

```python
pd.get_dummies(df, drop_first=True)
```

Benefits:

* Removes redundancy
* Prevents multicollinearity
* Keeps same predictive power
* Makes linear models stable

---

### Interview answer (memorize)

> We use drop_first=True to avoid the dummy variable trap, which causes multicollinearity due to redundant features.

---

## When `drop_first` matters

| Model Type          | Effect of Multicollinearity |
| ------------------- | --------------------------- |
| Linear Regression   | Affected                    |
| Logistic Regression | Affected                    |
| Decision Tree       | Not affected                |
| Random Forest       | Not affected                |
| XGBoost             | Not affected                |

Best practice:

* Use `drop_first=True` unless you have a strong reason not to

---

## Common Mistakes (IMPORTANT)

❌ Using Label Encoding for Nominal data
❌ Using One-Hot Encoding for Ordinal data
❌ Forgetting encoding before model training

All give **wrong or misleading signals**.

---

## Final Summary (Revision Box)

* Models cannot process text directly
* Categorical data must be converted to numbers
* Ordinal → **Ordinal Encoding**
* Nominal → **One-Hot Encoding**
* `drop_first=True` avoids multicollinearity
* This is a **high-frequency interview question**

---