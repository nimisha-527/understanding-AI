# How computers understand human language?

• Humans communicate in many different languages, but computer works with numbers.
• To simplify this NLP helps computer to convert human language to machine language.
• It summarizes text, videos and documents in a way that is understandable by computers.
• Examples:
  o Write to chatgpt -> “What is NLP?”
  o NLP converts the above text into numbers:
     What -> 0.82
     is -> 0.15
     NLP -> 0.97
     ? -> 0.33
  o Then it goes to model.
  o Then model generates a response.
• It helps computers understand the human language by analysing the structure, context of text or speech and meaning.

## Example diagram

```mermaid
flowchart LR
    A[Human language<br/>“What is NLP?”] --> B[NLP converts text<br/>into numbers]
    B --> C[Model]
    C --> D[Generated response]

    B -. Example .-> E[What → 0.82<br/>is → 0.15<br/>NLP → 0.97<br/>? → 0.33]

    classDef language fill:#E8F1FF,stroke:#3767B1,color:#16345C,stroke-width:2px
    classDef processing fill:#E8F8F1,stroke:#23845B,color:#174B36,stroke-width:2px
    classDef output fill:#FFF3DF,stroke:#C78319,color:#67420E,stroke-width:2px
    class A,E language
    class B,C processing
    class D output
```
