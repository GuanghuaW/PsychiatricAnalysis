# PsychiatricAnalysis

{
  "original_text": "The raw clinical note text as extracted from the source file, before any augmentation (e.g., before appending diagnosis code descriptions).",
  "note": "The clinical note text used as the base input for processing. In your pipeline this is typically identical to original_text (the note body) before augmentation.",
  "note_advanced": "The augmented model input text: the note content plus the concatenated code-description catalog (whole_desc) appended to the end, providing the label-space descriptions as context for the seq2seq model.",
  "answers": "The ground-truth target label in text form for the seq2seq task (e.g., a single big-code category rendered as '(k) <category name>' or the expected output string).",
  "predicted_abstract": "The model-generated prediction decoded to text, aligned to the same textual label format as answers.",
  "kw": "A list of top-N keywords/keyphrases extracted from the note using KeyBERT (stored as strings, typically unigram/bigram phrases).",
  "codes": "The ground-truth label(s) as numeric big-code category index/indices (integers). In the sample this is a single-element list.",
  "code_nums": "The set/list of unique big-code category indices derived from Diagnosis_Codes for that note (integers, possibly multi-label).",
  "Big_code": "A list of human-readable label strings corresponding to code_nums, formatted as '(k) ' + code_description[k]. Used to build labels and for readability.",
  "labels": "Tokenized target sequence IDs used for training/evaluation. It is the tokenizer output for the target text with PAD tokens replaced by -100 so they are ignored by the loss function.",
  "Diagnosis_Codes": "The raw diagnosis codes field from the source row (string representation of a list) used to derive big-code categories (code_nums).",
  "Gender": "Patient gender as provided in the source data (string).",
  "gender": "Patient gender (string). Same semantics as Gender; appears in different casing depending on which stage produced the record.",
  "DoB": "Patient date of birth as a string from the source data (used to compute Age).",
  "Age": "Patient age in years computed as (2023 - birth_year) in your preprocessing.",
  "age": "Patient age in years (integer). Same semantics as Age; appears in different casing depending on which stage produced the record.",
  "text": "A deduplication counter dictionary keyed by note text; used internally to count repeated notes (not typically part of the final dataset record unless explicitly exported)."
}
