
# Neural Network Weight Initialization

This project explores the effect of different **weight initialization techniques** on training deep neural networks. Implemented in **Python (NumPy)** with visualization using **Matplotlib**.

---

## 📌 Overview

Initialization plays a critical role in the performance of neural networks.
In this project, we compare three methods:

1. **Zero Initialization**

   * Sets all weights to zero.
   * ❌ Fails to break symmetry → network behaves like a linear model.
   * Accuracy: ~50% (random guessing).

2. **Random Initialization (large values)**

   * Weights initialized with large random values.
   * ✅ Breaks symmetry but can cause **exploding/vanishing gradients**.
   * Accuracy: ~83%.

3. **He Initialization**

   * Weights scaled using `np.sqrt(2 / fan_in)`.
   * ✅ Recommended for ReLU activations.
   * Fast convergence & high accuracy.
   * Accuracy: ~99% (train), ~96% (test).

---

## 📂 Project Structure

```
.
├── Initialization.ipynb     # Jupyter Notebook with experiments
├── init_utils.py            # Utility functions (forward, backward, loss, plotting)
├── public_tests.py          # Test cases for functions
├── README.md                # Project documentation
```

---

## 🚀 Getting Started

### Requirements

* Python 3.x
* NumPy
* Matplotlib
* scikit-learn
* Google Colab (optional, for running on Drive)

### Run

```bash
# Clone repo
git clone https://github.com/your-username/nn-initialization.git
cd nn-initialization

# Open notebook in Jupyter or Google Colab
```

---

## 📊 Results

| Initialization | Train Accuracy | Test Accuracy | Comments         |
| -------------- | -------------- | ------------- | ---------------- |
| Zeros          | 50%            | 50%           | Fails to learn   |
| Random (large) | 83%            | 86%           | Slow convergence |
| He             | 99%            | 96%           | Best performance |

---

## 🔑 Key Takeaways

* **Zeros → bad** (no symmetry breaking).
* **Large random → unstable** (gradients explode/vanish).
* **He Initialization → best** for ReLU networks.
