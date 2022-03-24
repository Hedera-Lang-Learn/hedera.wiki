Outlined in lemmatization/lemmatizer.lemmatize()

```mermaid

flowchart TD
    A[Raw Text] --> B[Language Service];
    B --> C{Is word_normalized in cache?]};
    C -- Yes --> D[return list of lemma strings];
    C -- No --> E[LatinLexicon];
```
