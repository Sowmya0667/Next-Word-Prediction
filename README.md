# Next Word Prediction with RNNs 📝

This project explores the task of next word prediction using different Recurrent Neural Network (RNN) architectures. The goal is to train a model on a text corpus that can predict the most likely word to follow a given sequence of text. The implementation is done using TensorFlow and Keras.

The project is based on the text from "The Adventures of Sherlock Holmes" by Arthur Conan Doyle.

-----

## 🧠 Models Experimented With

To find an effective architecture for this task, I implemented and trained three different types of RNNs:

1.  **LSTM (Long Short-Term Memory):** A standard RNN architecture that is excellent at learning from sequential data and capturing long-term dependencies.
2.  **GRU (Gated Recurrent Unit):** A simplified version of the LSTM with fewer parameters. It's computationally more efficient and often performs on par with LSTMs.
3.  **Bidirectional LSTM (BiLSTM):** An extension of the LSTM that processes the text sequence in both forward and backward directions, giving it a richer understanding of the context.

-----

## 📊 Model Comparison and Conclusion

After training and evaluating all three models, here's a summary of the findings:

| Model | Key Characteristics | Best For |
| :--- | :--- | :--- |
| **LSTM** | Good at capturing long-range context. | A solid baseline for sequence tasks. |
| **GRU** | Faster and computationally less expensive than LSTM. | Scenarios where training speed and efficiency are important. |
| **BiLSTM** | Understands context from both past and future words. | Tasks requiring a deep contextual understanding. |

### Which Model Was Best?

The **Bidirectional LSTM (BiLSTM)** is theoretically the most powerful architecture for this task. By processing the text in both directions, it gains a more complete understanding of the context surrounding each word, which should lead to more accurate predictions.

However, its complexity also makes it the most prone to **overfitting**, especially on smaller datasets. To achieve the best results with the BiLSTM, it's crucial to implement regularization techniques like **Dropout** and **Early Stopping**.

For a balance of performance and computational efficiency, the **GRU** is an excellent alternative. It trained faster than the LSTM and BiLSTM while still capturing the sequence patterns effectively.

-----

## 🔧 Project Workflow

The process for each model is the same to ensure a fair comparison:

1.  **Load Data:** The "Sherlock Holmes" text file is read into memory.
2.  **Tokenization:** The text is converted into a sequence of integers, where each integer represents a unique word.
3.  **Create Sequences:** The tokenized text is used to create input sequences (features) and corresponding output words (labels).
4.  **Padding:** All input sequences are padded to ensure they have a uniform length.
5.  **Model Training:** The model is built, compiled, and trained on the prepared data.
6.  **Text Generation:** A function is used to generate new text by providing a seed sentence and letting the model predict the next words.

-----

## 🔮 Future Improvements

**Hyperparameter Tuning**: Experiment with different learning rates, embedding sizes, and LSTM/GRU units.

**Use a Larger Dataset**: Training on a larger and more diverse text corpus would help the model generalize better.

**Try Transformer Models**: Implement a more modern architecture like a Transformer (e.g., GPT-2), which can capture even more complex language patterns.

  - **Hyperparameter Tuning:** Experiment with different learning rates, embedding sizes, and LSTM/GRU units.
  - **Use a Larger Dataset:** Training on a larger and more diverse text corpus would help the model generalize better.
  - **Try Transformer Models:** Implement a more modern architecture like a Transformer (e.g., GPT-2), which can capture even more complex language patterns.
