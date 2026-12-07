# AI-Powered Paraphrasing Tool

## 1. Assignment Overview

The AI-Powered Paraphrasing Tool is a Python-based application that uses Natural Language Processing (NLP) and deep learning techniques to rewrite sentences while attempting to preserve their original meaning.

The application uses a pretrained T5 transformer model to generate paraphrases. It also incorporates spelling correction, text cleaning and semantic similarity evaluation.

Users can interact with the application through a simple console interface and save their results in CSV format.

## 2. Assignment Objectives

- Develop an AI-powered paraphrasing application using Python.
- Generate alternative sentences while preserving their original meaning.
- Apply spelling correction and text cleaning.
- Evaluate semantic similarity between original and generated sentences.
- Save paraphrasing results for further analysis.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep learning framework |
| Hugging Face Transformers | T5 transformer model |
| Vamsi/T5_Paraphrase_Paws | Text paraphrasing |
| Sentence Transformers | Semantic similarity |
| all-MiniLM-L6-v2 | Sentence embeddings |
| TextBlob | Spelling correction |
| Pandas | Dataset management |
| NLTK | BLEU evaluation |
| ROUGE | Text comparison |
| CSV | Saving evaluation results |

## 4. Methodology

The application follows these stages:

1. **Input:** The user enters a sentence through the console.
2. **Tokenisation:** The input sentence is converted into tokens using the T5 tokenizer.
3. **Paraphrase generation:** The pretrained T5 model generates an alternative sentence.
4. **Spelling correction:** TextBlob checks and corrects possible spelling errors.
5. **Text cleaning:** Unnecessary spaces and punctuation formatting are corrected.
6. **Semantic evaluation:** Sentence Transformers calculates cosine similarity between the original and generated sentences.
7. **Output:** The application displays the original sentence, paraphrased sentence and similarity score.
8. **Storage:** Results are saved in a CSV file.

## 5. Sample Output

**Original sentence:**

Artificial intelligence is transforming the way people work and communicate.

**Generated paraphrase:**

Artificial intelligence is changing the way people work and communicate.

**Semantic similarity score:** 0.9501

This result indicates strong semantic similarity between the two sentences.

## 6. Model Evaluation

The model was tested using five different sentences covering artificial intelligence, education, exercise, climate change and data analysis.

### Evaluation Results

| Evaluation measure | Result |
|---|---:|
| Number of test sentences | 5 |
| Reworded sentences | 2 |
| Unchanged sentences | 3 |
| Average semantic similarity | 0.9821 |
| Average similarity percentage | 98.21% |
| Rewording rate | 40% |

### BLEU and ROUGE Results

For the initial artificial intelligence example:

| Metric | Score |
|---|---:|
| BLEU | 0.658 |
| ROUGE-1 | 0.900 |
| ROUGE-2 | 0.7778 |
| ROUGE-L | 0.900 |

The BLEU and ROUGE scores were calculated using the original sentence as the reference. They measure word overlap rather than independently establishing semantic accuracy.

## 7. Results and Discussion

The application successfully generated paraphrased text and calculated semantic similarity scores.

The five-sentence evaluation produced an average semantic similarity score of 98.21%. However, only two sentences were reworded, while three remained unchanged.

This indicates that the model generally retained the original wording and meaning but did not consistently generate alternative expressions.

Further improvements are required to increase paraphrasing diversity while maintaining semantic accuracy.

## 8. Limitations

- The model sometimes returns the original sentence without changing its wording.
- The current evaluation dataset contains only five sentences.
- TextBlob provides spelling correction but is not a complete grammar-checking system.
- Semantic similarity scores do not guarantee that meaning is perfectly preserved.
- BLEU and ROUGE results depend on the selected reference text.
- The application currently uses a pretrained model without task-specific fine-tuning.

## 9. Future Improvements

- Expand the evaluation dataset.
- Improve paraphrase diversity.
- Introduce multiple paraphrasing options.
- Add a more comprehensive grammar-checking system.
- Evaluate results against human-written reference paraphrases.
- Investigate fine-tuning the transformer model using a suitable paraphrasing dataset.
- Develop a more detailed evaluation framework.

## 10. Conclusion

The assignment demonstrates how transformer-based deep learning models can be used to develop an AI-powered paraphrasing application.

The application successfully integrates text generation, spelling correction, text cleaning, semantic similarity evaluation and CSV-based result storage.

Although the initial evaluation demonstrates strong semantic similarity, further work is needed to improve paraphrasing diversity and assess performance across a larger dataset.

Overall, the assignment provides a practical demonstration of Python, NLP and transformer-based deep learning techniques.
