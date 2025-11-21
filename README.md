# 🧬 Day 06: DNA Transcription Project

This project demonstrates the process of DNA transcription and translation in computational biology.

---

## 📚 Overview

The notebook covers the following steps:

1. **🔄 DNA Complementary Strand** - Find the complement of a DNA sequence
2. **📝 DNA to mRNA Transcription** - Convert DNA to mRNA
3. **✂️ mRNA Codon Splitting** - Break mRNA into 3-letter codons
4. **🧬 Codon to Amino Acid Translation** - Convert codons to amino acids
5. **⚗️ Mutation Analysis** - Introduce mutations and observe effects

---

## 🔑 Key Concepts & Code Examples

### 1️⃣ 🔄 DNA Complementary Strand

Finds the reverse complement of a DNA strand by pairing bases: A↔T, C↔G

```python
def complementary_strand(dna_seq):
    complement_map = str.maketrans('ATCG', 'TAGC')
    complement = dna_seq.translate(complement_map)
    return complement
```

**Explanation:** Each DNA base is mapped to its complement. For example, A becomes T and C becomes G.

---

### 2️⃣ 📝 DNA to mRNA Transcription

Converts DNA to mRNA by replacing thymine (T) with uracil (U)

```python
def dna_to_mrna(complement_seq):
    mrna = complement_seq.replace('T', 'U')
    return mrna
```

**Explanation:** During transcription, mRNA replaces T bases with U bases to create a temporary copy of genetic instructions.

---

### 3️⃣ ✂️ Split mRNA into Codons

Breaks mRNA sequence into groups of 3 bases (codons)

```python
def split_into_codons(mrna_seq):
    codons = [mrna_seq[i:i+3] for i in range(0, len(mrna_seq), 3)
              if len(mrna_seq[i:i+3]) == 3]
    return codons
```

**Explanation:** Codons are read in sets of 3. Each codon codes for a specific amino acid.

---

### 4️⃣ 🧬 Translate Codons to Amino Acids

Maps mRNA codons to their corresponding amino acids using the genetic code

```python
def translate_to_amino_acids(codons):
    amino_acid = "".join(codon_table.get(codon, '?') for codon in codons)
    return amino_acid
```

**Explanation:** The codon table contains 64 possible codons, each coding for one of 20 amino acids or a stop signal (\*).

---

### 5️⃣ ⚗️ Mutation Analysis

Simulates a point mutation in the DNA sequence

```python
mutated_dna = dna[:4] + 'A' + dna[5:]  # Change position 4 to A
mutated_mrna = dna_to_mrna(mutated_dna)
```

**Explanation:** A single base change can alter the mRNA sequence, potentially changing the resulting protein.

---

## 📊 Example Workflow

```
DNA:        ATGTCCTTTTTATTCG
Complement: TACAGGAAAATACGC
mRNA:       UACAGGAAAAUACGC
Codons:     ['UAC', 'AGG', 'AAA', 'UAC', 'GC']
Amino Acids: Y R K Y
```

---

## 🚀 Running the Code

Open `DNA_Transcription.ipynb` in Jupyter Notebook and run each cell sequentially to see the DNA transcription and translation process in action.

---

## 🎓 Learning Outcomes

- ✅ Understand how DNA is transcribed to mRNA
- ✅ Learn how mRNA is translated into proteins
- ✅ Observe effects of mutations on genetic sequences
- ✅ Practice functional programming in Python for bioinformatics
