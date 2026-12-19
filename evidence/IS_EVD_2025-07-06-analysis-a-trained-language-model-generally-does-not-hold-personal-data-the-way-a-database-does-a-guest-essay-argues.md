---
id: IS-EVD-2025-07-06-ANALYSIS-A-TRAINED-LANGUAGE-MODEL-GENERALLY-DOES-NOT-HOLD-PERSONAL-DATA-THE-WAY-A-DATABASE-DOES-A-GUEST-ESSAY-ARGUES
slug: 2025-07-06-analysis-a-trained-language-model-generally-does-not-hold-personal-data-the-way-a-database-does-a-guest-essay-argues
title: "Evidence: A trained language model generally does not hold personal data the way a database does, a guest essay argues"
collection: evidence
doc_type: evidence-capture
news_id: IS-NEWS-2025-07-06-ANALYSIS-A-TRAINED-LANGUAGE-MODEL-GENERALLY-DOES-NOT-HOLD-PERSONAL-DATA-THE-WAY-A-DATABASE-DOES-A-GUEST-ESSAY-ARGUES
news_file: news/IS_NEWS_2025-07-06-analysis-a-trained-language-model-generally-does-not-hold-personal-data-the-way-a-database-does-a-guest-essay-argues.md
publisher: "Future of Privacy Forum"
url: https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/
archived_url: 
captured: 2026-12-18T07:17:15Z
capture_status: captured
http_status: 200
article_author: "AI Hallucination Goes"
published: 2025-07-06
public_domain: false
text_sha256: fd193b1989c9ed4e2c7a514a7d599bffb0ff3c0d3fb1079646ad7a673e86bbf6
current_sha256: fd193b1989c9ed4e2c7a514a7d599bffb0ff3c0d3fb1079646ad7a673e86bbf6
last_checked: 2026-12-19
raw_record: "Supabase news_snapshots, slug 2025-07-06-analysis-a-trained-language-model-generally-does-not-hold-personal-data-the-way-a-database-does-a-guest-essay-argues, page SHA-256 a65659da826d8746b3cf15475a8ae8b05a5e772b66eb2a17ce32ea1efc504462"
collected_by: "Sean C. Harris, invisibleships.com"
copyright: "The article belongs to Future of Privacy Forum. Captured as evidence of the page on 2026-12-18; not republished on invisibleships.com."
disclaimer: meta/IS_META_terms.md
---
# Evidence: A trained language model generally does not hold personal data the way a database does, a guest essay argues

**Captured 2026-12-18 as evidence of the page as it appeared that day. All rights belong to Future of Privacy Forum.** This archive did not write it and takes no credit for it. Read the original at [https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/).

- **Original:** [https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/)
- **Written by:** AI Hallucination Goes
- **Published (as stated by the source):** 2025-07-06
- **Internet Archive copy:** none yet
- **This archive's summary:** `news/IS_NEWS_2025-07-06-analysis-a-trained-language-model-generally-does-not-hold-personal-data-the-way-a-database-does-a-guest-essay-argues.md`
- **Collected by:** Sean C. Harris, invisibleships.com. Written by and belongs to Future of Privacy Forum.
- **Fingerprint (SHA-256 of the captured text):** `fd193b1989c9ed4e2c7a514a7d599bffb0ff3c0d3fb1079646ad7a673e86bbf6`
- **Full page as fetched:** kept as the raw record in this archive's database (`news_snapshots`, SHA-256 `a65659da826d8746b3cf15475a8ae8b05a5e772b66eb2a17ce32ea1efc504462`).

## Captured text

[Guest Perspective](https://fpf.org/guest-perspectives/)

# Nature of Data in Pre-Trained Large Language Models

*The following is a guest post to the FPF blog by Yeong Zee Kin, the Chief Executive of the Singapore Academy of Law and FPF Senior Fellow. The guest blog reflects the opinion of the author only. Guest blog posts do not necessarily reflect the views of FPF.*

The phenomenon of memorisation has fomented significant debate over whether Large Language Models (LLM) store copies of the data that they are trained on.<sup>[1](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#7c52a23a-6434-4b45-a6bf-5a5ffe383ca9)</sup> In copyright circles, this has led to lawsuits such as the one by the New York Times against OpenAI that alleges that ChatGPT will reproduce NYT articles nearly verbatim.<sup>[2](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#17ecfd0d-31a8-48c8-a563-02ebea348c68)</sup> While in the privacy space, much ink has also been spilt over the question whether LLMs store personal data.

This blog post commences with an overview of what happens to data that is processed during LLM training<sup>[3](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#879309d4-3c36-4e4f-bb41-144af90c368a)</sup>: first, how data is tokenised, and second, how the model learns and embeds contextual information within the neural network. Next, it discusses how LLMs store data and contextual information differently from classical information storage and retrieval systems, and examines the legal implications that arise from this. Thereafter, it attempts to demystify the phenomenon of memorisation, to gain a better understanding of why partial regurgitation occurs. This blog post concludes with some suggestions on how LLMs can be used in AI systems for fluency, while highlighting the importance of providing grounding and the safeguards that can be considered when personal data is processed.

While this is not a technical paper, it aims to be sufficiently technical so as to provide an accurate description of the relevant internal components of LLMs and an explanation of how model training changes them. By demystifying how data is stored and processed by LLMs, this blog post aims to provide guidance on where technical measures can be most effectively applied in order to address personal data protection risks.

1. **What are the components of a Large Language Model?**

LLMs are causal language models that are optimised for predicting the next word based on previous words.<sup>[4](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#bd433f86-cace-4f32-b5a8-4407c90182de)</sup> An LLM comprises a parameter file, a runtime script and configuration files.<sup>[5](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#6c3ec008-e952-445f-8766-3fab9cbdd537)</sup> The LLM’s algorithm resides in the script, which is a relatively small component of the LLM.<sup>[6](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#49d6ac8e-dff7-4ec6-8e08-88b822b0d11d)</sup> Configuration and parameter files are essentially text files (i.e. data).<sup>[7](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#65c9ec53-d6c4-441d-9cf3-40daf04bbf22)</sup> Parameters are the learned weights and biases,<sup>[8](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#1d6df41f-2ec9-412f-b225-3381eebe8496)</sup> expressed as numerical values, that are crucial for the model’s prediction: they represent the LLM’s pre-trained state.<sup>[9](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#01103c58-bdd5-4a01-9e78-98f5588c90c7)</sup> In combination, the parameter file, runtime script and configuration files form a neural network.

There are two essential stages to model training. The first stage is tokenisation. This is when training data is broken down into smaller units (i.e. segmented) and converted into tokens. For now, think of each token as representing a word (we will discuss subword tokenisation later). Each token is assigned a unique ID. The mapping of each token to its unique ID is stored in a lookup table, which is referred to as the LLM’s vocabulary. The vocabulary is one of the LLM’s configuration files. The vocabulary plays an important role during inference: it is used to encode input text for processing and decode output sequences back into human-readable text (i.e. the generated response).

Figure 1. Sample vocabulary list from GPT-Legal; each token is associated with an ID (the vocabulary size of GPT-Legal is 128,256 tokens).

The next stage is embedding. This is a mathematical process that distills contextual information about each token (i.e. word) from the training data and encodes it into a numerical representation known as a vector. A vector is created for each token: this is known as the token vector. During LLM training, the mathematical representations of tokens (their vectors) are refined as the LLM learns from the training data. When LLM training is completed, token vectors are stored in the trained model. The mapping of the unique ID and token vector is stored in the parameter file as an embedding matrix. Token vectors are used by LLMs during inference to create the initial input vector that is fed through the neural network.

Figure 2. Sample embedding matrix from GPT-Legal: each row is one token vector, each value is one dimension (GPT-Legal has 128,256 token vectors, each with 4,096 dimensions)

LLMs are neural networks that may be visualised as layers of nodes with connections between them.<sup>[10](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#4e0feb08-72d7-42c5-967b-50b2d9e7ff9f)</sup> Adjustments to embeddings also take place in the neural network during LLM training. Model training adjusts the weights and biases of the connections between these nodes. This changes how input vectors are transformed as they pass through the layers of the neural network during inference. This produces an output vector that the LLM uses to compute a probability score for each potential token that may follow, which increases or decreases the probability that one token will follow another. The LLM uses these probability scores to select the next token through various sampling methods.<sup>[11](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#cc81a9e0-f592-4310-a8b0-23320e09612a)</sup> This is how LLMs predict the next token when generating responses.

In the following sections, we dive deeper into each of these stages to better understand how data is processed and stored in the LLM.

**Stage 1: Tokenisation of training data** 

During the tokenisation stage, text is converted into tokens. This is done algorithmically by applying the chosen tokenisation technique. There are different methods of tokenisation, each with its benefits and limitations. Depending on the tokenisation method used, each token may represent a word or a subword (i.e. segments of the word).

The method that is commonly used in LLMs is subword tokenisation.<sup>[12](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#806059ab-1a60-475b-9484-19045ae19ad0)</sup> It provides benefits over word-level tokenisation, such as a smaller vocabulary, which can lead to more efficient training.<sup>[13](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#e1320eed-0933-4765-b890-af701dd9fba3)</sup> Subword tokenisation analyses the training corpus to identify subword units based on the frequency with which a set of characters occurs. For example, “pseudonymisation” may be broken up into “pseudonym” and “isation”; while, “reacting” may be broken up into “re”, “act” and “ing”. Each subword forms its own token.

Taking this approach results in a smaller vocabulary since common prefixes (e.g. “re”) and suffixes (e.g. “isation” and “ing”) have their own tokens that can be re-used in combination with other stem words (e.g. combining with “mind” to form “remind” and “minding”). This improves efficiency during model training and inference. Subword tokens may also contain white space or punctuation marks. This enables the LLM to learn patterns, such as which subwords are usually prefixes, which are usually suffixes, and how frequently certain words are used at the start or end of a sentence.

Subword tokenisation also enables the LLM to handle out-of-vocabulary (OOV) words. This happens when the LLM is provided with a word during inference that it did not encounter during training. By segmenting the new word into subwords, there is a higher chance that the subwords of the OOV word are found in its vocabulary. Each subword token is assigned a unique ID. The mapping of a token with its unique ID is stored in a lookup table in a configuration file, known as the vocabulary, which is a crucial component of the LLM. It should be noted that this is the only place within the LLM where human-readable text appears. The LLM uses the unique ID of the token in all its processing.

The training data is encoded by replacing subwords with their unique ID before processing.<sup>[14](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#a23f1386-aee9-4d30-873b-6c4f0f8c84c3)</sup> This process of converting the original text into a sequence of IDs corresponding to tokens is referred to as tokenisation. During inference, input text is also tokenised for processing. It is only at the decoding stage that human-readable words are formed when the output sequence is decoded by replacing token IDs with the matching subwords in order to generate a human-readable response.

**Stage 2: Embedding contextual information**

Complex contextual information can be reflected as patterns in high-dimensional vectors. The greater the complexity, the higher the number of features that are needed. These are reflected as parameters of the high dimension vectors. Contrariwise, low dimension vectors contain fewer features and have lower representational capacity.

The embedding stage of LLM training captures the complexities of semantics and syntax as high dimension vectors. The semantic meaning of words, phrases and sentences and the syntactic rules of grammar and sentence structure are converted into numbers. These are reflected as values in a string of parameters that form part of the vector. In this way, the semantic meaning of words and relevant syntactic rules are *embedded* in the vector: i.e. embeddings.

During LLM training, a token vector is created for each token. The token vector is adjusted to reflect the contextual information about the token as the LLM learns from the training corpus. With each iteration of LLM training, the LLM learns about the relationships of the token, e.g. where it appears and how it relates to the tokens before and after. In order to embed all this contextual information, the token vector has a large number of parameters, i.e. it is a high dimension vector. At the end of LLM training, the token vector is fixed and stored in the pre-trained model. Specifically, the mapping of unique ID and token vector is stored as an embedding matrix in the parameter file.

Model training also embeds contextual information in the layers of the neural network by adjusting the connections between nodes. As the LLM learns from the training corpus during model training, the weights of connections between nodes are modified. These adjustments encode patterns from the training corpus that reflect the semantic meaning of words and the syntactic rules governing their usage.<sup>[15](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#7e2e198b-74de-434e-9963-e4b462b6d7ff)</sup> Training may also increase or decrease the biases of nodes. Adjustments to model weights and bias affect how input vectors are transformed as they pass through the layers of the neural network. These are reflected in the model’s parameters. Thus, contextual information is also embedded in the layers of the neural network during LLM training. Contextual embeddings form the deeper layers of the neural network.

Contextual embeddings increase or decrease the likelihood that one token will follow another when the LLM is generating a response. During inference, the LLM converts the input text into tokens and looks up the corresponding token vector from its embedding matrix. The model also generates contextual representations that capture how the token relates to other tokens in the sequence. Next, the LLM creates an input vector by combining the static token vector and the contextual vector. As input vectors pass through the neural network, they are transformed by the contextual embeddings in its deeper layers. Output vectors are used by the LLM to compute probability scores for the tokens, which reflect the likelihood that one subword (i.e. token) will follow another. LLMs generate responses using the computed probability scores. For instance, based on these probabilities, it is more likely that the subword that follows “re” is going to be “mind” or “turn” (since “remind” and “return” are common words), less likely to be “purpose” (unless the training dataset contains significant technical documents where “repurpose” is used); and extremely unlikely to be “step” (since “restep” is not a recognised word).

Thus, LLMs capture the probabilistic relationships between tokens based on patterns in the training data and as influenced by training hyperparameters. LLMs do not store the entire phrase or textual string that was processed during the training phase in the same way that this would be stored in a spreadsheet, database or document repository. While LLMs do not store specific phrases or strings, they are able to generalise and create new combinations based on the patterns they have learnt from the training corpus.

2\. **Do LLMs store personal data?**

Personal data is information about an individual who can be identified or is identifiable from the information on its own (i.e. direct) or in combination with other accessible information (i.e. indirect).<sup>[16](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#9943b084-b3a8-4520-9f6e-46dd4e15ede0)</sup> From this definition, several pertinent characteristics of personal data may be identified. First, personal data is information in the sense that it is a collection of several datapoints. Second, that collection must be associated with an individual. Third, that individual must be identifiable from the collection of datapoints alone or in combination with other accessible information. This section examines whether data that is stored in LLMs retain these qualities.

An LLM does not store personal data in the way that a spreadsheet, database or document repository stores personal data. Billing and shipping information about a customer may be stored as a row in a spreadsheet; the employment details, leave records, and performance records of an employee may be stored as records in the tables of a relational database; and the detailed curriculum vitae of prospective, current and past employees may be contained in separate documents stored in a document repository. In these information storage and retrieval systems, personal data is stored intact and its association with the individual is preserved: the record may also be retrieved in its entirety or partially. In other words, each collection of datapoints about an individual is stored as a separate record; and if the same datapoint is common to multiple records, it appears in each of those records.[17](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#57e852e8-ddd8-4c0d-892c-eca823e06830)

Additionally, information storage and retrieval systems are designed to allow structured queries to select and retrieve specific records, either partially or in its entirety. The integrity of storage and retrieval underpins data protection obligations such as accuracy and data security (to prevent unauthorised alteration or deletion), and data subject rights such as correction and erasure.

For the purpose of this discussion, imagine that the training dataset comprises billing and shipping records that contain names, addresses and contact information such as email addresses and telephone numbers. During training, subword tokens are created from names in the training corpus. These may be used in combination to form names and may also be used to form email addresses (since many people use a variation of their names for their email address) and possibly even street names (since names are often named after famous individuals). The LLM is able to generate billing and shipping information that conform to the expected patterns, but the information will likely be incorrect or fictitious. This explains the phenomenon of hallucinations.

During LLM training, personal data is segmented into subwords during tokenisation. This adaptation or alteration of personal data amounts to processing, which is why a legal basis must be identified for model training. The focus of this discussion is the nature of the tokens and embeddings that are stored within the LLM *after model training*: are they still in the nature of personal data? The first observation that may be made is that many words that make up names (or other personal information) may be segmented into subwords. For example, “Edward” may not be stored in the vocabulary as is but segmented into the subwords “ed” and “ward”. Both these subwords can be used during decoding to form other words, such as “edit” and “forward”. This example shows how a word that started as part of a name (i.e. personal data), after segmentation, produces subwords that can be reused to form other types of words (some of which may be personal data, some of which may not be personal data).

Next, while the vocabulary may contain words that correspond to names or other types of identifiers, the way they are stored in the lookup table as discrete tokens removes the quality of identification from the word. A lookup table is essentially that: a table. It may be sorted by alphanumeric or chronological order (e.g. recent entries are appended to the end of the table). The vocabulary stores datapoints but not the association between datapoints that enables them to form a collection which can relate to an identifiable individual. By way of illustration, having the word “Coleman” in the vocabulary as a token is neither here nor there, since it could equally be the name of Hong Kong’s highest-ranked male tennis player (Coleman Wong) or the street that the Singapore Academy of Law is located (Coleman Street). The vocabulary does not store any association of this word to either Coleman Wong (as part of his name) or to the Chief Executive of the Singapore Academy of Law (as part of his office address).

Furthermore, subword tokenisation enables a token to be used in multiple combinations during inference. Keeping with this illustration, the token “Coleman” may be used in combination with either “Wong” or “Street” when the LLM is generating a response. The LLM does not store “Coleman Wong” as a name or “Coleman Street” as a street name. The association of datapoints to form a collection is not stored. What the LLM stores are learned patterns about how words and phrases typically appear together, based on what it observed in the training data. Hence, if there are many persons named “Coleman” in the training dataset but with different surnames, and no one else whose address is “Coleman Street”, then the LLM is likely to predict a different word after “Coleman” during inference.

Thus, LLMs do not store personal data in the same manner as traditional information storage and retrieval systems; more importantly, they are not designed to enable query and retrieval of personal data. To be clear, personal data in the training corpus is processed during tokenisation. Hence, a legal basis must be identified for model training. However, model training does not learn the associations of datapoints *inter se* nor the collection of datapoints with an identifiable individual, such that the data that is ultimately stored in the LLM loses the quality of personal data.[18](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#aae908f5-1b85-4db7-a148-d8ed247fc77a)

**3. What about memorisation?** 

A discussion of how LLMs store and reproduce data is incomplete without a discussion of the phenomenon of memorisation. This is a characteristic of LLMs that reflects the patterns of words that are found in sufficiently large quantities in the training corpus. When certain combination of words or phrases appear consistently and frequently in the training corpus, the probability of predicting that combination of words or phrases increases.

Memorisation in LLMs is closely related to two key machine learning concepts: bias and overfitting. Bias occurs when training data overrepresents certain patterns, causing models to develop a tendency toward reproducing those specific sequences. Overfitting occurs when a model learns training examples too precisely, including noise and specific details, rather than learning generalisable patterns. Both phenomena exacerbate memorisation of training data, particularly personal information that appears frequently in the dataset. For example, Lee Kuan Yew is Singapore’s first prime minister post-Independence with significant global influence; he lived at 38 Oxley Road. LLMs trained on a corpus of data from the Internet would have learnt this. Hence, ChatGPT is able to produce a response (without searching the Web) about who he is and where he lived. It is able to **reproduce** (as opposed to retrieve) personal data about him because they appeared in the training corpus in a significant volume. Because this sequence of words appeared frequently – and often – in the training corpus, when the LLM is given the sequence of words “Lee Kuan”, the probability of predicting “Yew” is significantly higher than any other word; and in the context of name and address of Singapore’s first prime minister, the probability of predicting Lee Kuan Yew and 38 Oxley Road is significantly higher than others.

This explains the phenomenon of memorisation. Memorisation occurs when the LLM learns frequent patterns and reproduces closely related datapoints. It should be highlighted that this reproduction is probabilistic. This is not the same as query and retrieval of data stored as records in deterministic information systems.

The first observation to be made is that whilst this is acceptable for famous figures, the same cannot be said for private individuals. Knowing that this phenomenon reflects the training corpus, the obvious thing to avoid is the use of personal data for training of LLMs. This exhortation applies equally to developers of pre-trained LLMs and deployers who may fine-tune LLMs or engage in other forms of post-training, such as reinforcement learning. There are ample good practices for this. Techniques may be applied on the training corpus before model training to remove, reduce or hide personal data: e.g. pseudonymisation (to de-identify individuals in the training corpus), data minimisation (to exclude unnecessary personal data) and differential privacy (adding random noise to obfuscate personal data). When inclusion of personal data in the training corpus is unavoidable, there are mitigatory techniques that can be applied to the trained model.

One such example is machine unlearning, a technique currently under active research and development, that has the potential of removing the influence of specific data points from the trained model. This technique may be applied to reduce the risk of reproducing personal data.

Another observation that may be made is that the reproduction of personal data is not verbatim but paraphrased, hence it is also referred to as partial regurgitation. This underscores the fact that the LLM does not store the associations between datapoints necessary to make them a collection of information about an individual. Even if personal data is reproduced, it is because of the high probability scores for that combination of words, and not the output of a query and retrieval function. Paraphrasing may introduce distortions or inaccuracies when reproducing personal data, such as variations in job titles or appointments. Reproduction is also inconsistent and oftentimes incomplete.

Unsurprising, since the predictions are probabilistic after all.

Finally, it bears reiterating that personal data is not stored as is but segmented into subwords, and reproduction of personal data is probabilistic, with no absolute guarantee that a collection of datapoints about an individual will always be reproduced completely or accurately. Thus, reproduction is not the same as retrieval. Parenthetically, it may also be reasoned that if the tokens and embeddings do not possess the quality of personal data, their combination during inference is processing of data, but just not the processing of *personal data*. Be that as it may, the risk of reproducing personal data – however, incomplete and inaccurate – can and must still be addressed. Technical measures such as output filters can be implemented as part of the AI system. These are directed at the responses generated by the model and not the model itself.

4\. **How should we use LLMs to process personal data?**

LLMs are not designed or intended to store and retrieve personal data in the same way that traditional information storage and retrieval systems are; but they can be used to process personal data. In AI systems, LLMs provide fluency during the generation of responses. LLMs can incorporate personal data in their responses when personal data is **provided**, e.g., personal data provided as part of user prompts, or when user prompts cause the LLM to reproduce personal data as part of the generated response.

When LLMs are provided with user prompts that include reference documents that provide grounding for the generated response, the documents may also contain personal data. For example, a prompt to generate a curriculum vitae (CV) in a certain format may contain a copy of an outdated resume, a link to a more recent online bio and a template the LLM is to follow when generating the CV. The LLM can be constrained by well-written prompts to generate an updated CV using the personal information provided and formatted in accordance with the template. In this example, the personal data that the LLM uses will likely be from the sources that have been provided by the user and not from the LLM’s vocabulary.

Further, the LLM will paraphrase the information in the CV that it generates. The randomness of the predicted text is controlled by adjusting the temperature of the LLM. A higher temperature setting will increase the chance that a lower probability token will be selected as the prediction, thereby increasing the creativity (or randomness) of the generated response. Even at its lowest temperature setting, the LLM may introduce mistakes by paraphrasing job titles and appointments or combining information from different work experiences. These errors occur because the LLM generates text based on learned probabilities rather than factual accuracy. For this reason, it is important to vet and correct generated responses, even if proper grounding has been provided.

A more systematic way of providing grounding is through Retrieval Augmented Generation (RAG) whereby the LLM is deployed in an AI system that includes a trusted source, such as a knowledge management repository. When a query is provided, it is processed by the AI system’s embedding model which converts the entire query into an embedding vector that captures its semantic meaning. This embedding vector is used to conduct a semantic search. This works by identifying embeddings in the vector database (i.e. a database containing document embeddings precomputed from the trusted source) that have the closest proximity (e.g. via Euclidean or cosine distance).<sup>[19](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#2023b376-fbb7-404a-a9ca-16a0e84025da)</sup> These distance metrics measure how similar the semantic meanings are. Embeddings that are close together (e.g. nearest neighbour) are said to be semantically similar.<sup>[20](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#35555cd2-e0fd-4285-9fa1-119e4ef49277)</sup> Semantically similar passages are retrieved from the repository and appended to the prompt that is sent to the LLM for the generation of a response. The AI system may generate multiple responses and select the most relevant one based on either semantic similarity to the query or in accordance with a re-ranking mechanism (e.g. heuristics to improve alignment with intended task).

**5. Concluding remarks**

LLMs are not designed to store and retrieve information (including personal data). From the foregoing discussion, it may be said that LLMs do not store personal data in the same manner as information storage and retrieval systems. Data stored in the LLM’s vocabulary do not retain the relationships necessary for the retrieval of personal data completely or accurately. The contextual information embedded in the token vectors and neural network reflects patterns in the training corpus. Given how tokens are stored and re-used, the contextual embeddings are not intended to provide the ability to store the relationships between datapoints such that the collection of datapoints is able to describe an identifiable individual.

By acquiring a better understanding of how LLMs store and process data, we are able to design better trust and safety guardrails in the AI systems that they are deployed in. LLMs play an important role in providing fluency during inference, but they are not intended to perform query and retrieval functions. These functions are performed by other components of the AI system, such as the vector database or knowledge management repository in a RAG implementation.

Knowing this, we can focus our attention on those areas that are most efficacious in preventing the unintended reproduction of personal data in generated responses. During model development, steps may be taken to address the risk of the reproduction of personal data. These are steps for developers who undertake post-training, such as fine tuning and reinforcement learning.

(a) First, technical measures may be applied to the training corpus to remove, minimise, or obfuscate personal data. This reduces the risk of the LLM memorising personal data.

(b) Second, new techniques like model unlearning may be applied to reduce the influence of specific data points when the trained model generates a response.

When deploying LLMs in AI systems, steps may also be taken to protect personal data. The measures are very dependent on intended use cases of the AI system and the assessed risks. Crucially, these are measures that are within the ken of most deployers of LLMs (by contrast, a very small number of deployers will have the technical wherewithal to modify LLMs directly through post-training).

(a) First, remove or reduce personal data from trusted sources if personal data is unnecessary for the intended use case. Good data privacy practices such as pseudonymisation and data minimisation should be observed.

(b) Second, if personal data is necessary, store and retrieve them from trusted sources. Use information storage and retrieval systems that are designed to preserve the confidentiality, integrity and accuracy of stored information. Personal data from trusted sources can thus be provided as grounding for prompts to the LLM.

(c) Third, consider implementing data loss prevention measures in the AI system. For example, prompt filtering reduces the risk of including unauthorised personal data in user prompts. Likewise, output filtering reduces the risk of unintended reproduction of personal data in responses generated by the AI system.

Taking a holistic approach enables deployers to introduce appropriate levels of safeguards to reduce the risks of unintended reproduction of personal data.[21](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#526fd67f-4dd6-4025-877a-d0df9044ffb9)

1. Memorisation is often also known as *partial* regurgitation, which does not require verbatim reproduction; regurgitation, on the other hand, refers to the phenomenon of LLMs reproducing verbatim excerpts of text from their training data.
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#7c52a23a-6434-4b45-a6bf-5a5ffe383ca9-link)
2. The Times Sues OpenAI and Microsoft Over A.I. Use of Copyrighted Work (27 Dec 2023) New York Times; see also, Audrey Hope “NYT v. OpenAI: The Times’s About-Face” (10 April 2024) Harvard Law Review. 
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#17ecfd0d-31a8-48c8-a563-02ebea348c68-link)
3. This paper deals with the processing of text for training LLMs. It does not deal with other types of foundational models, such as multi-model models that can handle text as well as images and audio.
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#879309d4-3c36-4e4f-bb41-144af90c368a-link)
4. See, e.g., van Eijk R, Gray S and Smith M, ‘Technologist Roundtable: Key Issues in AI and Data Protection’ (2024) [https://fpf.org/wp-content/uploads/2024/12/Post-Event-Summary-and-Takeaways-\_-FPF-Roundtable-on-AI-and-Privacy-1-2.pdf](https://fpf.org/wp-content/uploads/2024/12/Post-Event-Summary-and-Takeaways-_-FPF-Roundtable-on-AI-and-Privacy-1-2.pdf) (accessed 26 June 2025). [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#bd433f86-cace-4f32-b5a8-4407c90182de-link)
5. Christopher Samiullah, “The Technical User’s Introduction to Large Language Models (LLMs)” [https://christophergs.com/blog/intro-to-large-language-models-llms](https://christophergs.com/blog/intro-to-large-language-models-llms) (accessed 3 July 2025).
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#6c3ec008-e952-445f-8766-3fab9cbdd537-link)
6. LLM model packages contain different components depending on their intended use. Inference models like ChatGPT are optimized for real-time conversation and typically share only the trained weights, tokenizer, and basic configuration files—while keeping proprietary training data, fine-tuning processes, system prompts, and foundation models private. In contrast, open source research models like LLaMA 2 often include comprehensive documentation about training datasets, evaluation metrics, reproducibility details, complete model weights, architecture specifications, and may release their foundation models for further development, though the raw training data itself is rarely distributed due to size and licensing constraints. See, e.g., [https://huggingface.co/docs/hub/en/model-cards](https://huggingface.co/docs/hub/en/model-cards) (accessed 26 June 2025).
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#49d6ac8e-dff7-4ec6-8e08-88b822b0d11d-link)
7. Configuration files are usually stored as readable text files, while parameter files are stored in compressed binary formats to save space and improve processing speed.
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#65c9ec53-d6c4-441d-9cf3-40daf04bbf22-link)
8. Weights influence the connections between nodes, while biases influence the nodes themselves: “Neural Network Weights: A Comprehensive Guide” [https://www.coursera.org/articles/neural-network-weights (accessed 4 July 2025).](<https://www.coursera.org/articles/neural-network-weights (accessed 4 July 2025).>) [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#1d6df41f-2ec9-412f-b225-3381eebe8496-link)
9. An LLM that is ready for developers to use for inference is referred to as pre-trained. Developers may deploy the pre-trained LLM as is, or they may undertake further training using their private datasets. An example of such post-training is fine-tuning. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#01103c58-bdd5-4a01-9e78-98f5588c90c7-link)
10.  LLMs are made up of the parameter file, runtime script and configuration files which together form a neural network: *supra*, fn 5 and the discussion in the accompanying main text. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#4e0feb08-72d7-42c5-967b-50b2d9e7ff9f-link)
11. While it could pick the token with the highest probability score, this would produce repetitive, deterministic outputs. Instead, modern LLMs typically use techniques like temperature scaling or top-p sampling to introduce controlled randomness, resulting in more diverse and natural responses. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#cc81a9e0-f592-4310-a8b0-23320e09612a-link)
12. Yekun Chai, et al, “Tokenization Falling Short: On Subword Robustness in Large Language Models” arXiv:2406.11687, section 2.1.
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#806059ab-1a60-475b-9484-19045ae19ad0-link)
13. Word-level tokenisation results in a large vocabulary as every word stemming from a root word is treated as a separate word (e.g. consider, considering, consideration). It also has difficulties handling languages that do not use white spaces to establish word boundaries (e.g. Chinese, Korean, Japanese) or languages that use compound words (e.g. German).
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#e1320eed-0933-4765-b890-af701dd9fba3-link)
14.  WordPiece and Byte Pair Encoding are two common techniques used for subword tokenisation.
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#a23f1386-aee9-4d30-873b-6c4f0f8c84c3-link)
15. To be clear, the LLM learns relationships and not explicit semantics or syntax. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#7e2e198b-74de-434e-9963-e4b462b6d7ff-link)
16. Definition of personal data in Singapore’s Personal Data Protection Act 2012, s 2 and UK GDPR, s 4(1). [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#9943b084-b3a8-4520-9f6e-46dd4e15ede0-link)
17. Depending on the information storage and retrieval system used, common data points could be stored as multiple copies (eg XML database) or in a code list (eg, spreadsheet or relational database).
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#57e852e8-ddd8-4c0d-892c-eca823e06830-link)
18. Note from the editor: This statement should be read primarily within the framework of Singapore’s Personal Data Protection Act.
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#aae908f5-1b85-4db7-a148-d8ed247fc77a-link)
19. Masked language models (eg, BERT) are used for this, as these models are optimised to capture the semantic meaning of words and sentences better (but not textual generation). Masked language models enable semantic searches. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#2023b376-fbb7-404a-a9ca-16a0e84025da-link)
20. The choice of distance metric can affect the results of the search.
[↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#35555cd2-e0fd-4285-9fa1-119e4ef49277-link)
21. This paper benefited from reviewers who commented on earlier drafts. I wish to thank Pavandip Singh Wasan, Prof Lam Kwok Yan, Dr Ong Chen Hui and Rob van Eijk for their technical insight and very instructive comments; and Ms Chua Ying Hong, Jeffrey Lim and Dr Gabriela Zanfir-Fortuna for their very helpful suggestions. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#526fd67f-4dd6-4025-877a-d0df9044ffb9-link)

## Explore

## AI Hallucination Goes to Court: A Global Mapping of Emerging Legal Issues

## Understanding Data Embassies and Corridors

## Innovation and Data Privacy Are Not Natural Enemies: Insights from Korea’s Experience

## Rethinking Personal Data: The CJEU’s Contextual Turn in EDPS vs. SRB

## The Draghi Dilemma: The Right and the Wrong Way to Undertake GDPR Reform

## Nature of Data in Pre-Trained Large Language Models

## In a Landmark Judgment, The Inter-American Court of Human Rights Recognized an Autonomous Right to Informational Self-Determination

## China’s Interim Measures for the Management of Generative AI Services: A Comparison Between the Final and Draft Versions of the Text

## Unveiling China’s Generative AI Regulation

## What Happened to the Risk-Based Approach to Data Transfers?

#### Date

#### Issue

#### Guest Author

#### Also on FPF

For FPF staff analysis visit the [main FPF Blog →](https://fpf.org/blog/)

## Links found in the captured text

*Every link in the article, in order. The sources a reporter linked are part of the record.*

1. [Guest Perspective](https://fpf.org/guest-perspectives/)
2. [1](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#7c52a23a-6434-4b45-a6bf-5a5ffe383ca9)
3. [2](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#17ecfd0d-31a8-48c8-a563-02ebea348c68)
4. [3](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#879309d4-3c36-4e4f-bb41-144af90c368a)
5. [4](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#bd433f86-cace-4f32-b5a8-4407c90182de)
6. [5](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#6c3ec008-e952-445f-8766-3fab9cbdd537)
7. [6](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#49d6ac8e-dff7-4ec6-8e08-88b822b0d11d)
8. [7](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#65c9ec53-d6c4-441d-9cf3-40daf04bbf22)
9. [8](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#1d6df41f-2ec9-412f-b225-3381eebe8496)
10. [9](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#01103c58-bdd5-4a01-9e78-98f5588c90c7)
11. [10](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#4e0feb08-72d7-42c5-967b-50b2d9e7ff9f)
12. [11](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#cc81a9e0-f592-4310-a8b0-23320e09612a)
13. [12](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#806059ab-1a60-475b-9484-19045ae19ad0)
14. [13](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#e1320eed-0933-4765-b890-af701dd9fba3)
15. [14](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#a23f1386-aee9-4d30-873b-6c4f0f8c84c3)
16. [15](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#7e2e198b-74de-434e-9963-e4b462b6d7ff)
17. [16](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#9943b084-b3a8-4520-9f6e-46dd4e15ede0)
18. [17](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#57e852e8-ddd8-4c0d-892c-eca823e06830)
19. [18](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#aae908f5-1b85-4db7-a148-d8ed247fc77a)
20. [19](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#2023b376-fbb7-404a-a9ca-16a0e84025da)
21. [20](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#35555cd2-e0fd-4285-9fa1-119e4ef49277)
22. [21](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#526fd67f-4dd6-4025-877a-d0df9044ffb9)
23. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#7c52a23a-6434-4b45-a6bf-5a5ffe383ca9-link)
24. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#17ecfd0d-31a8-48c8-a563-02ebea348c68-link)
25. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#879309d4-3c36-4e4f-bb41-144af90c368a-link)
26. [https://fpf.org/wp-content/uploads/2024/12/Post-Event-Summary-and-Takeaways-\_-FPF-Roundtable-on-AI-and-Privacy-1-2.pdf](https://fpf.org/wp-content/uploads/2024/12/Post-Event-Summary-and-Takeaways-_-FPF-Roundtable-on-AI-and-Privacy-1-2.pdf)
27. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#bd433f86-cace-4f32-b5a8-4407c90182de-link)
28. [https://christophergs.com/blog/intro-to-large-language-models-llms](https://christophergs.com/blog/intro-to-large-language-models-llms)
29. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#6c3ec008-e952-445f-8766-3fab9cbdd537-link)
30. [https://huggingface.co/docs/hub/en/model-cards](https://huggingface.co/docs/hub/en/model-cards)
31. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#49d6ac8e-dff7-4ec6-8e08-88b822b0d11d-link)
32. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#65c9ec53-d6c4-441d-9cf3-40daf04bbf22-link)
33. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#1d6df41f-2ec9-412f-b225-3381eebe8496-link)
34. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#01103c58-bdd5-4a01-9e78-98f5588c90c7-link)
35. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#4e0feb08-72d7-42c5-967b-50b2d9e7ff9f-link)
36. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#cc81a9e0-f592-4310-a8b0-23320e09612a-link)
37. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#806059ab-1a60-475b-9484-19045ae19ad0-link)
38. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#e1320eed-0933-4765-b890-af701dd9fba3-link)
39. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#a23f1386-aee9-4d30-873b-6c4f0f8c84c3-link)
40. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#7e2e198b-74de-434e-9963-e4b462b6d7ff-link)
41. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#9943b084-b3a8-4520-9f6e-46dd4e15ede0-link)
42. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#57e852e8-ddd8-4c0d-892c-eca823e06830-link)
43. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#aae908f5-1b85-4db7-a148-d8ed247fc77a-link)
44. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#2023b376-fbb7-404a-a9ca-16a0e84025da-link)
45. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#35555cd2-e0fd-4285-9fa1-119e4ef49277-link)
46. [↩︎](https://fpf.org/blog/nature-of-data-in-pre-trained-large-language-models/#526fd67f-4dd6-4025-877a-d0df9044ffb9-link)
47. [main FPF Blog →](https://fpf.org/blog/)

## Images in the article

*Listed, not copied: each image's address, its description and its caption as published. Not part of the fingerprint.*

1. [https://fpf.org/wp-content/uploads/2025/07/fig-1-549x1024.png](https://fpf.org/wp-content/uploads/2025/07/fig-1-549x1024.png). Description: fig 1
2. [https://fpf.org/wp-content/uploads/2025/07/Fig-2.png](https://fpf.org/wp-content/uploads/2025/07/Fig-2.png). Description: fig 2
3. [https://fpf.org/wp-content/uploads/2026/10/shutterstock_2725170177-300x169.jpg](https://fpf.org/wp-content/uploads/2026/10/shutterstock_2725170177-300x169.jpg)
4. [https://fpf.org/wp-content/uploads/2026/06/shutterstock_2619502173-300x200.jpg](https://fpf.org/wp-content/uploads/2026/06/shutterstock_2619502173-300x200.jpg). Description: global,network,connections:,digital,world,map
5. [https://fpf.org/wp-content/uploads/2026/01/shutterstock_2414135399-300x200.jpg](https://fpf.org/wp-content/uploads/2026/01/shutterstock_2414135399-300x200.jpg)

## Change log

- **2026-12-18:** captured.

---

## Critical Disclaimer on Transcripts and Accusations

Transcripts and statements recorded in this archive are external communications and do NOT represent the author's beliefs, views, or intent. Nothing here accuses, blames, or alleges malfeasance by any named person, company, or government body, and all of this information requires independent verification.

The full Critical Disclaimer, copyright and terms are in meta/IS_META_terms.md, and at https://www.invisibleships.com/disclaimer.
