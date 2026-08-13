---
tags:
- sentence-transformers
- sentence-similarity
- feature-extraction
- dense
- generated_from_trainer
- dataset_size:220
- loss:TripletLoss
base_model: BAAI/bge-large-en-v1.5
widget:
- source_sentence: 'Job Title: Full Stack Developer

    Job Description: Hiring a Full Stack Developer with strong Python backend skills,
    frontend development using HTML, CSS, JavaScript, and experience with SQL databases.

    Core Skills: Python, JavaScript, HTML, CSS, Flask, React, SQL

    Secondary Skills: Docker, AWS, CI/CD, Git'
  sentences:
  - Backend Python developer with strong API development skills, database integration,
    and backend performance optimization.
  - Full Stack Developer with experience in Python, Flask, REST APIs, HTML, CSS, JavaScript,
    and SQL databases. Built full-stack web applications.
  - Network administrator managing servers and IT infrastructure.
- source_sentence: 'Job Title: Frontend Developer

    Job Description: Hiring Frontend Developer to build enterprise-grade UI platforms.

    Core Skills: HTML, CSS, JavaScript, React, UI Development

    Secondary Skills: TypeScript, Tailwind, Webpack'
  sentences:
  - Frontend Developer experienced in building enterprise-grade UI platforms.
  - Administrative assistant handling clerical work.
  - Business Analyst experienced in gap analysis and solution design.
- source_sentence: 'Job Title: Java Developer

    Job Description: Seeking Java Developer to develop backend services for web and
    mobile applications.

    Core Skills: Java, Spring Boot, Hibernate, REST APIs, SQL

    Secondary Skills: Microservices, Docker, Kafka'
  sentences:
  - Java Developer experienced in developing backend services for web and mobile applications.
  - Data Scientist with experience building machine learning models, data pipelines,
    and analytics dashboards using Python and SQL.
  - Project coordinator handling schedules and documentation.
- source_sentence: 'Job Title: Frontend Developer

    Job Description: Seeking Frontend Developer to build UI for cloud-based applications.

    Core Skills: HTML, CSS, JavaScript, React, UI Development

    Secondary Skills: TypeScript, Tailwind, Webpack'
  sentences:
  - Data Analyst experienced in operational and logistics analytics.
  - Training coordinator organizing training programs.
  - Frontend Developer skilled in building UI for cloud-based applications.
- source_sentence: 'Job Title: Java Developer

    Job Description: Hiring Java Developer with experience in message queues and event-driven
    systems.

    Core Skills: Java, Spring Boot, Hibernate, REST APIs, SQL

    Secondary Skills: Microservices, Docker, Kafka'
  sentences:
  - SEO specialist managing website optimization.
  - DevOps Engineer skilled in AWS, Jenkins CI/CD, Docker, Kubernetes, and container
    orchestration.
  - Java Developer skilled in message queues, Kafka, and event-driven architectures.
pipeline_tag: sentence-similarity
library_name: sentence-transformers
---

# SentenceTransformer based on BAAI/bge-large-en-v1.5

This is a [sentence-transformers](https://www.SBERT.net) model finetuned from [BAAI/bge-large-en-v1.5](https://huggingface.co/BAAI/bge-large-en-v1.5). It maps sentences & paragraphs to a 1024-dimensional dense vector space and can be used for semantic textual similarity, semantic search, paraphrase mining, text classification, clustering, and more.

## Model Details

### Model Description
- **Model Type:** Sentence Transformer
- **Base model:** [BAAI/bge-large-en-v1.5](https://huggingface.co/BAAI/bge-large-en-v1.5) <!-- at revision d4aa6901d3a41ba39fb536a557fa166f842b0e09 -->
- **Maximum Sequence Length:** 512 tokens
- **Output Dimensionality:** 1024 dimensions
- **Similarity Function:** Cosine Similarity
<!-- - **Training Dataset:** Unknown -->
<!-- - **Language:** Unknown -->
<!-- - **License:** Unknown -->

### Model Sources

- **Documentation:** [Sentence Transformers Documentation](https://sbert.net)
- **Repository:** [Sentence Transformers on GitHub](https://github.com/huggingface/sentence-transformers)
- **Hugging Face:** [Sentence Transformers on Hugging Face](https://huggingface.co/models?library=sentence-transformers)

### Full Model Architecture

```
SentenceTransformer(
  (0): Transformer({'max_seq_length': 512, 'do_lower_case': True, 'architecture': 'BertModel'})
  (1): Pooling({'word_embedding_dimension': 1024, 'pooling_mode_cls_token': True, 'pooling_mode_mean_tokens': False, 'pooling_mode_max_tokens': False, 'pooling_mode_mean_sqrt_len_tokens': False, 'pooling_mode_weightedmean_tokens': False, 'pooling_mode_lasttoken': False, 'include_prompt': True})
  (2): Normalize()
)
```

## Usage

### Direct Usage (Sentence Transformers)

First install the Sentence Transformers library:

```bash
pip install -U sentence-transformers
```

Then you can load this model and run inference.
```python
from sentence_transformers import SentenceTransformer

# Download from the 🤗 Hub
model = SentenceTransformer("sentence_transformers_model_id")
# Run inference
sentences = [
    'Job Title: Java Developer\nJob Description: Hiring Java Developer with experience in message queues and event-driven systems.\nCore Skills: Java, Spring Boot, Hibernate, REST APIs, SQL\nSecondary Skills: Microservices, Docker, Kafka',
    'Java Developer skilled in message queues, Kafka, and event-driven architectures.',
    'SEO specialist managing website optimization.',
]
embeddings = model.encode(sentences)
print(embeddings.shape)
# [3, 1024]

# Get the similarity scores for the embeddings
similarities = model.similarity(embeddings, embeddings)
print(similarities)
# tensor([[ 1.0000, -0.9838,  0.9997],
#         [-0.9838,  1.0000, -0.9819],
#         [ 0.9997, -0.9819,  1.0000]])
```

<!--
### Direct Usage (Transformers)

<details><summary>Click to see the direct usage in Transformers</summary>

</details>
-->

<!--
### Downstream Usage (Sentence Transformers)

You can finetune this model on your own dataset.

<details><summary>Click to expand</summary>

</details>
-->

<!--
### Out-of-Scope Use

*List how the model may foreseeably be misused and address what users ought not to do with the model.*
-->

<!--
## Bias, Risks and Limitations

*What are the known or foreseeable issues stemming from this model? You could also flag here known failure cases or weaknesses of the model.*
-->

<!--
### Recommendations

*What are recommendations with respect to the foreseeable issues? For example, filtering explicit content.*
-->

## Training Details

### Training Dataset

#### Unnamed Dataset

* Size: 220 training samples
* Columns: <code>sentence_0</code>, <code>sentence_1</code>, and <code>sentence_2</code>
* Approximate statistics based on the first 220 samples:
  |         | sentence_0                                                                         | sentence_1                                                                         | sentence_2                                                                       |
  |:--------|:-----------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------|:---------------------------------------------------------------------------------|
  | type    | string                                                                             | string                                                                             | string                                                                           |
  | details | <ul><li>min: 43 tokens</li><li>mean: 56.75 tokens</li><li>max: 92 tokens</li></ul> | <ul><li>min: 11 tokens</li><li>mean: 17.23 tokens</li><li>max: 42 tokens</li></ul> | <ul><li>min: 7 tokens</li><li>mean: 9.58 tokens</li><li>max: 32 tokens</li></ul> |
* Samples:
  | sentence_0                                                                                                                                                                                                                                                                                                                                                  | sentence_1                                                                                                                                              | sentence_2                                                                    |
  |:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------|
  | <code>Job Title: Java Developer<br>Job Description: Looking for Java Developer with experience in Java 8+, multithreading, and performance optimization.<br>Core Skills: Java, Spring Boot, Hibernate, REST APIs, SQL<br>Secondary Skills: Microservices, Docker, Kafka</code>                                                                              | <code>Java Developer skilled in Java 8+, multithreading, and performance optimization techniques.</code>                                                | <code>Graphic designer specializing in UI and branding.</code>                |
  | <code>Job Title: Machine Learning Engineer<br>Job Description: Hiring a Machine Learning Engineer with strong Python skills, machine learning algorithms, model deployment, and data processing experience.<br>Core Skills: Python, Machine Learning, TensorFlow, PyTorch, Model Deployment<br>Secondary Skills: MLOps, Docker, Kubernetes, Cloud ML</code> | <code>Machine Learning Engineer experienced in Python, machine learning algorithms, model training, deployment, and large-scale data processing.</code> | <code>Frontend developer with experience in HTML, CSS, and JavaScript.</code> |
  | <code>Job Title: Frontend Developer<br>Job Description: Hiring Frontend Developer to work on cross-browser compatible web applications.<br>Core Skills: HTML, CSS, JavaScript, React, UI Development<br>Secondary Skills: TypeScript, Tailwind, Webpack</code>                                                                                              | <code>Frontend Developer experienced in building cross-browser compatible web applications.</code>                                                      | <code>Content writer creating blogs and marketing copy.</code>                |
* Loss: [<code>TripletLoss</code>](https://sbert.net/docs/package_reference/sentence_transformer/losses.html#tripletloss) with these parameters:
  ```json
  {
      "distance_metric": "TripletDistanceMetric.EUCLIDEAN",
      "triplet_margin": 5
  }
  ```

### Training Hyperparameters
#### Non-Default Hyperparameters

- `per_device_train_batch_size`: 4
- `per_device_eval_batch_size`: 4
- `multi_dataset_batch_sampler`: round_robin

#### All Hyperparameters
<details><summary>Click to expand</summary>

- `do_predict`: False
- `eval_strategy`: no
- `prediction_loss_only`: True
- `per_device_train_batch_size`: 4
- `per_device_eval_batch_size`: 4
- `gradient_accumulation_steps`: 1
- `eval_accumulation_steps`: None
- `torch_empty_cache_steps`: None
- `learning_rate`: 5e-05
- `weight_decay`: 0.0
- `adam_beta1`: 0.9
- `adam_beta2`: 0.999
- `adam_epsilon`: 1e-08
- `max_grad_norm`: 1
- `num_train_epochs`: 3
- `max_steps`: -1
- `lr_scheduler_type`: linear
- `lr_scheduler_kwargs`: None
- `warmup_ratio`: None
- `warmup_steps`: 0
- `log_level`: passive
- `log_level_replica`: warning
- `log_on_each_node`: True
- `logging_nan_inf_filter`: True
- `enable_jit_checkpoint`: False
- `save_on_each_node`: False
- `save_only_model`: False
- `restore_callback_states_from_checkpoint`: False
- `use_cpu`: False
- `seed`: 42
- `data_seed`: None
- `bf16`: False
- `fp16`: False
- `bf16_full_eval`: False
- `fp16_full_eval`: False
- `tf32`: None
- `local_rank`: -1
- `ddp_backend`: None
- `debug`: []
- `dataloader_drop_last`: False
- `dataloader_num_workers`: 0
- `dataloader_prefetch_factor`: None
- `disable_tqdm`: False
- `remove_unused_columns`: True
- `label_names`: None
- `load_best_model_at_end`: False
- `ignore_data_skip`: False
- `fsdp`: []
- `fsdp_config`: {'min_num_params': 0, 'xla': False, 'xla_fsdp_v2': False, 'xla_fsdp_grad_ckpt': False}
- `accelerator_config`: {'split_batches': False, 'dispatch_batches': None, 'even_batches': True, 'use_seedable_sampler': True, 'non_blocking': False, 'gradient_accumulation_kwargs': None}
- `parallelism_config`: None
- `deepspeed`: None
- `label_smoothing_factor`: 0.0
- `optim`: adamw_torch
- `optim_args`: None
- `group_by_length`: False
- `length_column_name`: length
- `project`: huggingface
- `trackio_space_id`: trackio
- `ddp_find_unused_parameters`: None
- `ddp_bucket_cap_mb`: None
- `ddp_broadcast_buffers`: False
- `dataloader_pin_memory`: True
- `dataloader_persistent_workers`: False
- `skip_memory_metrics`: True
- `push_to_hub`: False
- `resume_from_checkpoint`: None
- `hub_model_id`: None
- `hub_strategy`: every_save
- `hub_private_repo`: None
- `hub_always_push`: False
- `hub_revision`: None
- `gradient_checkpointing`: False
- `gradient_checkpointing_kwargs`: None
- `include_for_metrics`: []
- `eval_do_concat_batches`: True
- `auto_find_batch_size`: False
- `full_determinism`: False
- `ddp_timeout`: 1800
- `torch_compile`: False
- `torch_compile_backend`: None
- `torch_compile_mode`: None
- `include_num_input_tokens_seen`: no
- `neftune_noise_alpha`: None
- `optim_target_modules`: None
- `batch_eval_metrics`: False
- `eval_on_start`: False
- `use_liger_kernel`: False
- `liger_kernel_config`: None
- `eval_use_gather_object`: False
- `average_tokens_across_devices`: True
- `use_cache`: False
- `prompts`: None
- `batch_sampler`: batch_sampler
- `multi_dataset_batch_sampler`: round_robin
- `router_mapping`: {}
- `learning_rate_mapping`: {}

</details>

### Framework Versions
- Python: 3.12.12
- Sentence Transformers: 5.2.2
- Transformers: 5.1.0
- PyTorch: 2.5.1+cu121
- Accelerate: 1.12.0
- Datasets: 4.5.0
- Tokenizers: 0.22.2

## Citation

### BibTeX

#### Sentence Transformers
```bibtex
@inproceedings{reimers-2019-sentence-bert,
    title = "Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks",
    author = "Reimers, Nils and Gurevych, Iryna",
    booktitle = "Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing",
    month = "11",
    year = "2019",
    publisher = "Association for Computational Linguistics",
    url = "https://arxiv.org/abs/1908.10084",
}
```

#### TripletLoss
```bibtex
@misc{hermans2017defense,
    title={In Defense of the Triplet Loss for Person Re-Identification},
    author={Alexander Hermans and Lucas Beyer and Bastian Leibe},
    year={2017},
    eprint={1703.07737},
    archivePrefix={arXiv},
    primaryClass={cs.CV}
}
```

<!--
## Glossary

*Clearly define terms in order to be accessible across audiences.*
-->

<!--
## Model Card Authors

*Lists the people who create the model card, providing recognition and accountability for the detailed work that goes into its construction.*
-->

<!--
## Model Card Contact

*Provides a way for people who have updates to the Model Card, suggestions, or questions, to contact the Model Card authors.*
-->