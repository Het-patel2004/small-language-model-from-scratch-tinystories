### **1️⃣ Project Title**

**Small Language Model (SLM) Trained on TinyStories Dataset**

---

### **2️⃣ Brief One Line Summary**

A transformer-based language model trained from scratch to generate creative TinyStories-style text.

---

### **3️⃣ Overview**

This project demonstrates the end-to-end development of a small language model (≈50–60M parameters) inspired by GPT architecture.
It is trained on the **TinyStories** dataset — a synthetic dataset containing short children’s stories.
The model learns to understand context and generate coherent, human-like text.

The goal of this project is to explore transformer architectures, tokenization, and autoregressive text generation at a smaller, cost-friendly scale.

---

### **4️⃣ Problem Statement**

Large Language Models require massive compute and data — making them expensive and inaccessible.
This project addresses the challenge of:

✔ Building a **resource-efficient** language model
✔ Training a model that can **learn context and syntax**
✔ Generating text **similar in style and flow** to the TinyStories dataset

---

### **5️⃣ Dataset**

* **Name:** TinyStories
* **Source:** HuggingFace (GPT-3.5/GPT-4 generated)
* **Content:** Short stories written for children (age-appropriate and simple vocabulary)
* **Data Usage:** Stories were tokenized and split into training & validation sets

---

### **6️⃣ Tools and Technologies**

| Category       | Tools                      |
| -------------- | -------------------------- |
| Programming    | Python                     |
| Deep Learning  | PyTorch                    |
| Tokenizer      | TikToken (GPT-2 Tokenizer) |
| Data Handling  | NumPy, Datasets            |
| Visualization  | Matplotlib                 |
| Training Utils | tqdm, GPU acceleration     |

---

### **7️⃣ Methods**

✔ Transformer decoder-only architecture
✔ Positional embeddings
✔ Multi-head self-attention
✔ Cross-entropy loss optimization
✔ Training on sequence continuation tasks
✔ Generated stories via `model.generate()`

Training consisted of multiple iterations evaluating:

* Training loss
* Validation loss
* Model checkpointing using lowest validation loss

---

### **8️⃣ Key Insights**

📌 Even smaller models can produce surprising levels of creativity
📌 Increasing context window improves story coherence
📌 Proper tokenization significantly improves generation quality
📌 Learning curve shows model steadily improving narrative flow

---

### **9️⃣ Dashboard / Model / Output**

Here are **example generated outputs** from the notebook:

> *“Once upon a time there was a pond with a monster… the monster was scared of the ducks…”*
> *“A little girl went to the woods… she found a tiny dragon who loved cookies…”*

Outputs show the structure of stories with:

* Simple vocabulary
* Character-driven narratives
* Basic plot progression

---

### **🔟 How to Run this Project?**

```bash
# 1️⃣ Install dependencies
pip install torch datasets tiktoken matplotlib

# 2️⃣ Run the Jupyter Notebook
jupyter notebook SML_Final.ipynb

# 3️⃣ Generate text
# Modify the prompt in the last cell and execute
```

Ensure GPU support for faster training.

---

### **1️⃣1️⃣ Results & Conclusion**

✔ Successfully trained a small transformer model from scratch
✔ Achieved **coherent and grammatically correct** generated text
✔ Demonstrated that low-parameter models can still learn meaningful language structure

📝 **Conclusion:**
Small Language Models are practical, cost-effective, and useful for constrained learning applications like children’s storytelling.

---

### **1️⃣2️⃣ Future Work**

🚀 Planned improvements:

* Scaling model parameters for better language understanding
* Fine-tuning with story attributes (characters, morals, emotions)
* Adding evaluation metrics like perplexity
* Deploying model via Streamlit / Gradio web app

---

### **1️⃣3️⃣ Author & Contact**

👨‍💻 **Het Patel**
📧 Email: *[hetp9374@gmail.com](mailto:your.hetp9374@gmail.com)*
