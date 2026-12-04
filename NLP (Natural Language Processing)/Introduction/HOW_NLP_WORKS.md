# How NLP works?
So, we have seen what is NLP, now we will go through the steps on what goes on when you add a text or speech or docs on your GPT till you get response.

## Steps
1.  **Text or speech Input** : The data is fead to the machine.
     - User gives the text in form of sentence or document.
     - User records a audio or gives a video.
3.  **Pre-Processing** : The text is cleaned and prepared.
     - Any unwanted special characters are removed.
     - It reduces words like running to run to reduce computational complexity by standardizing word forms.
     - It ignores the words like is, the, to since they only add up to the junk as they are repetitive.
     - It combines large document into simpler format.
4. **Language Analysis** : Studies the structure and meaning behind the input.
     - Understands the nouns, pronouns, verbs and other parts of speech in a sentence.
     - Understands the meaning behind the sentence.
     - Identify the positive or negative sentiment in the sentence.
     - Identifies name, place, date, location.
     - Check the context around the word in the sentence.
5.  **Text Representation and Embedding techniques** : The text is converted to the numeric vectors.
     - Text Representation: the text is converted to numeric vectors so it can be understood by machine.
     - Traditional Embedding: Traditionally, the huge chunk of data used to be set by experts manually and the model used to read that.
     - Word Embedding: The NLP would read the word and will identify the meaning behind it.
     - Context Embedding: The NLP would read the context of the sentence and then identify the meaning behind it.
7.  **Model Training** : The converted numeric vector is sent to models to train them.
     - Traditional Training:
         - Older NLP used Statistical Methods.
         - Experts has to manually identify useful features (for example Counting certain words or phrases)
         - The model learned from these hand crafted features.
       - Modern Training:
         - NLP uses **neural networks**.
         - Instead of relying on the human designed features, the neural networks automatically learn from the pattern of large data.
         - It can read and understand the grammer, relationship and meaning behind the words more effectively.
        - LLMs are trained on massive datasets that can be reused to fine tune the tasks further.
9.  **Output Response** : The model now produces the results.
      - Text reply
      - Voice response
      - Translation
      - Summary
      - Prediction
