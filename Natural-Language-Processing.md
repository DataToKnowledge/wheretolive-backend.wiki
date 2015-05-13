Natural Language Processing Pipeline
------------------------

## 1. Text Cleaning

is a HTML cleaner which  removes markup tags and irrelevant text (i.e. words used as navigation menu, common header and footer, etc.) from HTML pages. The input HTML file will be cleaned. The relevant text is kept as input text of the following modules.

- Input: html
- Output: raw text

## 2. Tokenization and Sentence Detection

Splitter tool. It is used to split text into tokens

- Input: raw text
- Output: token, tokenid, tokenstart, tokenend, tokentype and tokennorm.

Output characteristic: One or more column(s) having a header represents the below data.

Output description:
- token: the token after applying the splitting rules.
- tokenid: token identification id which identify the token regards it’s serialisation in the input text.
- tokenstart: a number represents the start point of the token regards it’s position in the input text.
- tokenend: a number represents the end point of the token regards it’s position in the input text.
- tokentype: represents the status of the token as lower or upper case.
- tokennorm: is the normalisation of the token.

## 3. POS tagging

input: tokenized text “token column”.

output: pos tagged text “pos column”.

## 4. Lemmatization

input: token
output: lemma

## 5. Morphological Analysis (Stemming + part of speech)

Generally, the word **parsing** means taking an input and producing some sort of linguistic structure for it. The goal of **morphological parsing (stemming)** is to extract the structure of a given word. Here for structure we mean to extract the *morphemes* of a given words and apply *morphological rules*.

```
Example
Input: cats
Output: cat + N + PL
Where: cat and s are the morphemes 
```

The task of extracting morphemes from words is not trivial, because there are several forms of morphemes.
There are two base classes of morphemes:

1. stems: a stem is the main morpheme of the word
2. affixes: secondary morphemes add different meaning to the word

```
Example
Input: unbreakable
Output:

1. steam: break
2. affixes un-, -able
```

input: token
output: morpheme + part of speech

## 6. chunking