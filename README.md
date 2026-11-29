# tokenizer - Romanized Telugu BPE Tokenizer

A Byte Pair Encoding (BPE) tokenizer experiment built using Python to explore subword tokenization for **Romanized Telugu text**.

The project demonstrates how raw text can be converted into UTF-8 bytes, how frequently occurring adjacent byte pairs can be merged into new tokens, and how the resulting vocabulary can be used to encode and decode text.

## Overview

Tokenization is an important step in Natural Language Processing (NLP). It converts text into smaller units that can be processed by machine learning models.

This project explores a byte-level BPE approach using a Romanized Telugu dataset. Unlike word-level tokenization, BPE learns frequently occurring character and byte sequences and combines them into reusable subword tokens.

The implementation is developed in a Jupyter Notebook and includes the core steps of BPE vocabulary construction, encoding, and decoding.

## Features

- **Byte-level tokenization:** Converts input text into UTF-8 byte sequences.
- **BPE merge learning:** Identifies frequently occurring adjacent token pairs and merges them into new tokens.
- **Vocabulary construction:** Builds a vocabulary starting with 256 possible byte values and adds learned merge tokens.
- **Text encoding:** Converts input text into token IDs using the learned merge rules.
- **Text decoding:** Reconstructs readable text from token IDs.
- **Romanized Telugu support:** Uses Romanized Telugu text during the tokenization experiments.

## Dataset

A Romanized Telugu dataset was used as the text source for the tokenization experiments.

Romanized Telugu represents Telugu language content using Latin characters rather than the native Telugu script. This makes it useful for experimenting with tokenization patterns found in transliterated text, including common character combinations, syllables, and word fragments.

The notebook includes Romanized Telugu examples alongside Telugu-script text to demonstrate byte-level processing.

**Note:** The dataset itself is not included in this repository. The vocabulary file contains the generated token representations.

## Project Structure

```text
tokenizer-main/
│
├── bpe_dev.ipynb       # BPE implementation and experiments
│
├── vocab/
│   └── vocab1.txt      # Vocabulary containing token IDs and byte sequences
│
├── LICENSE             # MIT License
│
└── README.md           # Project documentation
```

## How It Works

The tokenizer follows these main steps:

### 1. Convert Text into Bytes

The input text is encoded using UTF-8 and converted into a sequence of integer byte values.

```python
text = "namaskaram"
tokens = list(text.encode("utf-8"))
```

This provides an initial sequence of byte-level tokens.

### 2. Calculate Pair Frequencies

The tokenizer identifies adjacent token pairs and counts how frequently each pair occurs.

```python
def get_stats(ids):
    counts = {}

    for pair in zip(ids, ids[1:]):
        counts[pair] = counts.get(pair, 0) + 1

    return counts
```

### 3. Merge the Most Frequent Pair

The most frequently occurring adjacent pair is replaced with a new token ID.

Each merge creates a new vocabulary entry representing the combined byte sequence.

### 4. Build the Vocabulary

The initial vocabulary contains 256 byte tokens (IDs 0–255).

New tokens are added for every learned merge, and the corresponding merge rules are stored for later encoding.

### 5. Encode Text

The encoder applies the learned merge rules to convert input text into a sequence of token IDs.

### 6. Decode Tokens

The decoder reconstructs the original byte sequence from token IDs and decodes it back into UTF-8 text.

## Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Basic understanding of Python and NLP concepts

### Installation

Clone the repository:

```bash
git clone https://github.com/varshith-jureddi/tokenizer-main.git
```

Navigate to the project directory:

```bash
cd tokenizer-main
```

Install Jupyter Notebook if it is not already installed:

```bash
pip install notebook
```

### Run the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `bpe_dev.ipynb` and execute the cells sequentially to explore the tokenizer implementation.

## Vocabulary

The generated vocabulary is available in:

```text
vocab/vocab1.txt
```

The file contains 50,256 indexed entries representing byte-level tokens and learned byte sequences.

Each entry maps a token ID to its corresponding byte representation.

## Limitations and Future Improvements

This project is an experimental implementation intended to understand the fundamentals of BPE tokenization.

Potential improvements include:

- Integrating the complete Romanized Telugu dataset into a reproducible training pipeline.
- Implementing vocabulary generation directly from the dataset.
- Adding reusable tokenizer training, encoding, and decoding modules.
- Evaluating tokenization efficiency using compression ratios.
- Comparing tokenization results across different text samples.
- Adding automated tests for encoding and decoding correctness.
- Supporting configurable vocabulary sizes and merge counts.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

**Varshith Jureddi**

GitHub: [@varshith-jureddi](https://github.com/varshith-jureddi)