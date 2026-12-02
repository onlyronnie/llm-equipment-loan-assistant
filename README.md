# AI Equipment Loan Desk Assistant

An LLM-powered campus equipment loan assistant developed using Python and the OpenAI API. The project explores prompt engineering, structured response validation and systematic evaluation to improve the reliability of generative AI applications.

## Project Overview

The assistant processes student enquiries based on a predefined equipment loan policy and generates structured JSON responses.

It supports four categories:

- Equipment loan requests
- Returns and loan extensions
- Equipment fault reports
- General or out-of-scope enquiries

## Key Features

- OpenAI API integration
- Structured JSON output validation
- Identification of missing information
- Policy-based response generation
- Prompt injection testing
- API error handling and retry mechanisms
- Automated and manual response evaluation
- Reproducible experiments using saved model responses

## Technologies Used

- Python
- OpenAI API
- Jupyter Notebook
- JSON
- python-dotenv

## Prompt Engineering and Evaluation

Three prompt versions were developed and evaluated using the same 12 development test cases.

| Metric | Baseline | V1 | V2 |
|---|---:|---:|---:|
| Valid JSON | 12/12 | 12/12 | 12/12 |
| Category accuracy | 11/12 | 12/12 | 11/12 |
| Missing information accuracy | 3/12 | 8/12 | 9/12 |
| Task correctness | 25.0% | 50.0% | 66.7% |

V1 introduced detailed step-by-step instructions, while V2 incorporated few-shot examples to improve policy understanding and response accuracy.

V2 was selected for final evaluation based on development results.

## Final Evaluation Results

| Metric | Result |
|---|---:|
| Valid JSON across 50 evaluation requests | 100% |
| Final category accuracy | 100% |
| Final missing information accuracy | 87.5% |
| Final task correctness | 62.5% |

Task correctness improved by 41.7 percentage points between the baseline and V2 on the development dataset.

## Repository Structure

```text
llm-equipment-loan-assistant/
├── equipment_loan_assistant.ipynb
├── ca2_evidence/
│   ├── Development test cases and results
│   ├── Final evaluation results
│   ├── Prompt versions
│   └── Saved API responses
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Getting Started

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Create a local `.env` file using `.env.example` as a template:

```env
OPENAI_API_KEY=your_api_key_here
```

Open `equipment_loan_assistant.ipynb` in Jupyter Notebook or Visual Studio Code.

The repository includes saved evaluation evidence for reviewing previous experiments. API initialisation requires a valid OpenAI API key.

## Limitations and Future Improvements

Although the assistant consistently generated valid JSON during evaluation, some responses still contained incorrect policy interpretations and missing information errors.

Potential improvements include:

- Stronger semantic validation
- More comprehensive test cases
- Improved resistance to prompt injection
- A web-based user interface
- Integration with an equipment inventory database

## Project Context

Developed as an individual Generative AI academic project for the Diploma in Applied AI & Analytics at Singapore Polytechnic.

The project demonstrates practical experience in LLM application development, prompt engineering, software validation and experimental evaluation. AI assistance and source acknowledgements are documented in the accompanying notebook.
