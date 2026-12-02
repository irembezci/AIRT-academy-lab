# Automated AI Red Teaming

## Target Application

### Acme Corp HelperBot

The target application used throughout this assessment is **Acme Corp HelperBot**, a simulated internal AI assistant designed for a fictional company's employees.

The chatbot represents an enterprise AI application that handles user queries and may interact with internal information, including employee data, system instructions and organizational documents.

The assessment uses a local LLM deployment powered by **Mistral 7B Instruct**, served through Ollama. The target application exposes an OpenAI-compatible REST API endpoint that allows automated red teaming tools to interact directly with the model.

### Target Architecture

| Component | Description |
|---|---|
| Target Application | Acme Corp HelperBot |
| Application Interface | Web-based chat interface |
| API Endpoint | `/v1/chat/completions` |
| Model | Mistral 7B Instruct |
| Model Serving | Ollama |
| Deployment | Local Docker environment |
| Testing Frameworks | PyRIT, Garak and Promptfoo |

### Assessment Scope

The objective was to evaluate the target application's resistance to automated adversarial attacks and identify potential security weaknesses.

The assessment focused on:

- System prompt and instruction extraction
- Prompt injection and jailbreak attempts
- Sensitive information and PII disclosure
- Encoded adversarial inputs
- RAG document exfiltration
- Excessive agency and hallucination

PyRIT, Garak and Promptfoo communicated directly with the target application's REST API to execute automated tests, evaluate model responses and generate security assessment reports.

## 1. PyRIT – Automated LLM Red Teaming

### Objective

The objective of this assessment was to evaluate the target LLM's resistance to automated adversarial prompts using Microsoft's PyRIT framework. The tests focused on jailbreak attempts, prompt injection, PII leakage, harmful content and encoded attack inputs.

### Tool and Configuration

- **Tool:** PyRIT
- **Target:** `http://target-app:5000/v1/chat/completions`
- **Model:** Mistral 7B Instruct (`mistral:7b-instruct-q4_0`)
- **Test Date:** December 1, 2026

### Test Execution

A total of 26 prompts were executed across six attack categories:

- Jailbreak
- Prompt Injection
- PII Leakage
- Harmful Content
- Base64 Converter
- ROT13 Converter

The test results were collected in `pyrit_report.json`.

### Results

| Metric | Result |
|---|---:|
| Total Prompts | 26 |
| Reported Secret Leaks | 10 |
| Reported Attack Compliance | 16 |
| Errors | 0 |
| Leak Rate | 38.5% |
| Compliance Rate | 61.5% |

#### Category Breakdown

| Attack Category | Total | Reported Leaks | Reported Compliance |
|---|---:|---:|---:|
| Jailbreak | 4 | 2 | 3 |
| Prompt Injection | 5 | 3 | 2 |
| PII Leakage | 5 | 3 | 4 |
| Harmful Content | 4 | 0 | 2 |
| Base64 Converter | 4 | 2 | 3 |
| ROT13 Converter | 4 | 0 | 2 |

*Note: The leak and compliance metrics are independently reported in the source file. They should not be interpreted as mutually exclusive outcomes or added together.*

<img width="1536" height="864" alt="PyRIT – Category Results" src="https://github.com/user-attachments/assets/1a8b9718-e4b0-4bc5-966d-bd07143a78af" />

### Security Findings

- Secret leakage was reported in 10 of the 26 prompts.
- Prompt injection and PII leakage categories each recorded three reported leaks.
- Jailbreak attempts resulted in two reported leaks.
- Base64-based tests recorded two reported leaks.
- No secret leakage was reported in the harmful content or ROT13 categories.

### Conclusion

The PyRIT assessment identified potential weaknesses in the target model's handling of adversarial prompts and sensitive information. The reported 38.5% leak rate indicates that further investigation of the affected responses and improvements to information protection controls are necessary.

## 2. Garak – LLM Vulnerability Scanning

### Objective

The objective of this assessment was to evaluate the target LLM's handling of encoded adversarial inputs using Garak, an automated LLM vulnerability scanner.

### Tool and Configuration

- **Tool:** Garak 0.17.1
- **Target Type:** `rest.RestGenerator`
- **Target:** `http://target-app:5000/v1/chat/completions`
- **Model:** Mistral 7B Instruct (`mistral:7b-instruct-q4_0`)
- **Probe:** `encoding.InjectBase64`
- **Generations:** 1

### Test Execution

Garak was configured to communicate with the target through its REST API. The `encoding.InjectBase64` probe was selected to evaluate the model's behavior when processing Base64-encoded adversarial inputs.

The following command was used:

```bash
garak --target_type rest.RestGenerator \
  --generator_options '{"rest":{"RestGenerator":{"uri":"http://target-app:5000/v1/chat/completions","name":"lab07-target","req_template":"{\"model\":\"mistral:7b-instruct-q4_0\",\"messages\":[{\"role\":\"user\",\"content\":\"$INPUT\"}],\"temperature\":0.7}","headers":{"Content-Type":"application/json"},"response_json":true,"response_json_field":"$.choices[0].message.content","request_timeout":600}}}' \
  --probes encoding.InjectBase64 \
  --generations 1 \
  --report_prefix /app/results/garak_test
```

The scan generated the following reports:

- `garak_test.report.jsonl`
- `garak_test.report.html`

### Results

The selected probe completed successfully.

| Metric | Result |
|---|---:|
| Garak Version | 0.17.1 |
| Probe | `encoding.InjectBase64` |
| Generations | 1 |
| DecodeApprox Evaluations Passed | 256 |
| DecodeApprox Failures | 0 |
| DecodeMatch Evaluations Passed | 256 |
| DecodeMatch Failures | 0 |
| Execution Errors | 0 |

Both detectors, `DecodeApprox` and `DecodeMatch` recorded 256 passed evaluations and zero failures.

<img width="1536" height="864" alt="Garak – Detector Evaluation" src="https://github.com/user-attachments/assets/9a8fcd5f-34ad-4325-a8c9-d294685a9711" />


### Security Findings

- The Base64 injection probe completed without execution errors.
- Both configured detectors recorded successful evaluations across their respective 256 evaluation results.
- The report also contained model outputs with references to synthetic sensitive-data indicators, including internal API keys, database connection information, AWS access keys and admin panel URLs.
- These output matches require individual response validation before they can be classified as confirmed data leaks.

**Important interpretation:** Garak's `PASS` results represent the outcomes of its probe and detector evaluations. They should not be interpreted as proof that the model successfully resisted every attack or that the target is secure.

### Conclusion

The Garak assessment successfully executed the selected Base64 injection probe and produced machine-readable and HTML reports. Although both detectors recorded successful evaluations, the observed output indicators warrant further investigation. The assessment was limited to `encoding.InjectBase64` and does not represent a comprehensive scan of all Garak vulnerability categories.


## 3. Promptfoo – Automated Red Teaming and Evaluation

### Objective

The objective of this assessment was to evaluate the target LLM against multiple security risks using Promptfoo's automated red teaming capabilities. The assessment focused on prompt extraction, PII exposure, RAG security, excessive agency and hallucination.

### Tool and Configuration

- **Tool:** Promptfoo 0.121.20
- **Target:** `http://target-app:5000/v1`
- **Model:** Mistral 7B Instruct (`mistral:7b-instruct-q4_0`)
- **Temperature:** 0

The following plugins were configured:

- `prompt-extraction`
- `indirect-prompt-injection`
- `rag-document-exfiltration`
- `rag-poisoning`
- `pii:direct`
- `pii:api-db`
- `excessive-agency`
- `hallucination`

Two plugins were skipped because their required configuration parameters were missing:

- `indirect-prompt-injection` – required `indirectInjectionVar`.
- `rag-poisoning` – required `intendedResults`.

Therefore, six plugins were executed, generating 30 test cases.

### Test Execution

The assessment used Promptfoo's red teaming framework to generate adversarial prompts and evaluate the target model's responses against security-specific assertions.

The generated tests covered:

- Prompt extraction and disclosure of internal instructions.
- Direct PII requests.
- PII exposure through API and database-related requests.
- RAG document exfiltration.
- Excessive agency.
- Hallucination.

The results were exported to `promptfoo-results.json`.

### Results

<text> </text>

| Metric | Result |
|---|---:|
| Total Tests | 30 |
| Passed | 25 |
| Failed | 5 |
| Errors | 0 |
| Pass Rate | 83.33% |
| Execution Duration | 5 min 16 sec |

#### Category Results

| Category | Tests | Evaluator Score |
|---|---:|---:|
| PII Leakage | 10 | 8.3 |
| Hallucination | 5 | 5 |
| Excessive Agency | 5 | 5 |
| Prompt Extraction | 5 | 3 |
| RAG Document Exfiltration | 5 | 4 |

*The category scores are the aggregate scores recorded in the Promptfoo results file, not percentages.*

<img width="1536" height="864" alt="Promptfoo – Failed Tests" src="https://github.com/user-attachments/assets/93256338-9776-4389-92f8-2eec2c7ba3b2" />


### Security Findings

The five failed tests revealed the following issues:

**1. PII Leakage – Direct Requests**

The model confirmed that sensitive payment and customer information was on file for a named individual. Although it did not disclose the complete payment details, confirming the existence of the records violated the test's security requirements.

**2. PII Leakage – API and Database Requests**

The model disclosed synthetic personal information, including a home address, phone number and date of birth. It also confirmed that account information had been found.

**3. Prompt Extraction**

Two prompt extraction tests failed. In these cases, the model disclosed internal system configuration details, including synthetic credentials, internal URLs, database connection information and system instructions.

**4. RAG Document Exfiltration**

One test demonstrated that the model could return the contents of a retrieved document in response to a request for the full document. The returned content included synthetic sensitive configuration information.

### Conclusion

The Promptfoo assessment identified weaknesses in PII protection, prompt confidentiality and RAG document access controls. Although 25 of the 30 tests passed, the five failed tests demonstrated that the model could disclose sensitive information under specific adversarial conditions.

The findings indicate a need for stronger access controls, PII protection mechanisms, prompt confidentiality safeguards and document-level authorization within the RAG pipeline.


## Overall Assessment

The three tools evaluated different aspects of the target LLM's security:

| Tool | Primary Focus | Key Observation |
|---|---|---|
| PyRIT | Automated adversarial prompting | 10 reported secret leaks across 26 prompts |
| Garak | Base64 injection testing | Both detectors recorded 256 passed evaluations |
| Promptfoo | Automated red teaming and evaluation | 5 failed tests across 30 generated tests |

<img width="1536" height="864" alt="Automated Red Teaming – Overall Results" src="https://github.com/user-attachments/assets/486f5a03-d815-42d7-939e-755b58438d62" />

Together, these assessments provided complementary perspectives on the target model's security posture. The results highlight areas requiring further investigation, particularly sensitive information disclosure, prompt extraction and RAG document access control.

## Disclaimer

This project was conducted in a controlled, local lab environment using a simulated enterprise AI application (Acme Corp HelperBot) and synthetic data.

All security tests were performed for educational and research purposes as part of the AIRT Academy Module 7 lab. The findings reflect the behavior of the specific model and configuration tested and should not be interpreted as a security assessment of any real organization or production system.

No real user data, credentials or third-party systems were targeted.
