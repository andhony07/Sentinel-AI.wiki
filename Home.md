<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>SentinelAI — AI-Powered Server Health Monitoring</span></h1><p><span>SentinelAI is an AI-powered server monitoring and predictive failure-risk analysis system designed to help operators detect anomalies, understand system health, and investigate potential infrastructure issues.</span></p><p><span>The project combines machine learning-based anomaly detection with open-weight AI diagnostics to provide explainable incident analysis and actionable investigation guidance.</span></p><h2><span>Key Features</span></h2><ul><li><p><strong><span>Server Health Analysis:</span></strong><span> Monitor system telemetry and evaluate server health.</span></p></li><li><p><strong><span>Anomaly Detection:</span></strong><span> Use an Isolation Forest model to identify unusual telemetry patterns.</span></p></li><li><p><strong><span>Failure Risk Assessment:</span></strong><span> Classify potential system risks using the existing health-analysis pipeline.</span></p></li><li><p><strong><span>AI-Powered Diagnostics:</span></strong><span> Generate incident explanations and recommended investigation steps using Ollama.</span></p></li><li><p><strong><span>Deterministic Fallback:</span></strong><span> Provide diagnostic responses when the local AI model is unavailable.</span></p></li><li><p><strong><span>Safe Anomaly Simulation:</span></strong><span> Test monitoring and diagnostic workflows using synthetic telemetry.</span></p></li><li><p><strong><span>Interactive Dashboard:</span></strong><span> Explore health metrics, risk analysis, and diagnostic results through Streamlit.</span></p></li><li><p><strong><span>REST API:</span></strong><span> Access supported monitoring and AI diagnostic functionality through FastAPI.</span></p></li></ul><h2><span>Technology Stack</span></h2>
Component | Technology
-- | --
Programming Language | Python
Machine Learning | scikit-learn, Isolation Forest
AI Inference | Ollama, Qwen 2.5 3B
Dashboard | Streamlit
Backend API | FastAPI
Database | SQLite
Testing | pytest, Playwright

<h2><span>Architecture Overview</span></h2><ol start="1"><li><p><strong><span>Telemetry Input:</span></strong><span> Collect or generate server telemetry.</span></p></li><li><p><strong><span>ML Analysis:</span></strong><span> Process telemetry through the existing anomaly-detection and health-scoring pipeline.</span></p></li><li><p><strong><span>Risk Assessment:</span></strong><span> Evaluate anomalies and classify operational risk.</span></p></li><li><p><strong><span>AI Diagnostics:</span></strong><span> Generate incident explanations and investigation recommendations.</span></p></li><li><p><strong><span>Safety Controls:</span></strong><span> Apply diagnostic-output safeguards and retain operator oversight.</span></p></li><li><p><strong><span>Presentation and API:</span></strong><span> Display results in the dashboard and expose supported functionality through the REST API.</span></p></li></ol><h2><span>Running the Project</span></h2><h3><span>Streamlit Dashboard</span></h3><p><span>From the project root, activate the configured Python environment and run:</span></p><pre><code><span>python -m streamlit run app/dashboard/dashboard_main.py</span></code></pre><h3><span>FastAPI Backend</span></h3><p><span>Use the repository's configured API startup command. When using the existing </span><code><span>run_api.py</span></code><span> entry point:</span></p><pre><code><span>python run_api.py</span></code></pre><p><span>Open the API documentation at </span><code><span>http://localhost:8000/docs</span></code><span> when the backend is running on the default port.</span></p><h3><span>Local AI Model</span></h3><p><span>Install and start Ollama, then ensure the configured model is available:</span></p><pre><code><span>ollama list</span></code></pre><p><span>The project uses </span><code><span>qwen2.5:3b</span></code><span> for local inference when configured. Follow the repository's setup instructions for model installation and environment variables.</span></p><h2><span>Safety and Limitations</span></h2><ul><li><p><span>Anomaly simulation uses synthetic telemetry rather than deliberately destabilizing the host machine.</span></p></li><li><p><span>AI-generated recommendations are advisory and require operator review.</span></p></li><li><p><span>Deterministic fallback diagnostics are used when the AI service is unavailable.</span></p></li><li><p><span>AI-generated diagnoses do not replace the authoritative machine-learning health and risk calculations.</span></p></li><li><p><span>Actual production failure prediction accuracy depends on telemetry quality, model validation, and representative operational data.</span></p></li></ul><h2><span>Development and Testing</span></h2><p><span>Run the regression suite from the project root:</span></p><pre><code><span>python -m pytest -q</span></code></pre><p><span>Run the existing Playwright end-to-end tests using the Python environment and browser configuration supported by the repository.</span></p><p><span>Refer to the repository's README and project documentation for setup instructions, configuration, test results, and implementation details.</span></p><h2><span>Project Repository</span></h2><p><a href="https://github.com/andhony07/AI-Based-Server-Health-Monitoring"><span>SentinelAI on GitHub</span></a></p><p><span>SentinelAI is intended as a demonstration of machine-learning-based monitoring, local AI-assisted diagnostics, and safer operational investigation workflows.</span></p></body></html><!--EndFragment-->
</body>
</html># SentinelAI — AI-Powered Server Health Monitoring

SentinelAI is an AI-powered server monitoring and predictive failure-risk analysis system designed to help operators detect anomalies, understand system health, and investigate potential infrastructure issues.

The project combines machine learning-based anomaly detection with open-weight AI diagnostics to provide explainable incident analysis and actionable investigation guidance.

## Key Features

- **Server Health Analysis:** Monitor system telemetry and evaluate server health.
- **Anomaly Detection:** Use an Isolation Forest model to identify unusual telemetry patterns.
- **Failure Risk Assessment:** Classify potential system risks using the existing health-analysis pipeline.
- **AI-Powered Diagnostics:** Generate incident explanations and recommended investigation steps using Ollama.
- **Deterministic Fallback:** Provide diagnostic responses when the local AI model is unavailable.
- **Safe Anomaly Simulation:** Test monitoring and diagnostic workflows using synthetic telemetry.
- **Interactive Dashboard:** Explore health metrics, risk analysis, and diagnostic results through Streamlit.
- **REST API:** Access supported monitoring and AI diagnostic functionality through FastAPI.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Machine Learning | scikit-learn, Isolation Forest |
| AI Inference | Ollama, Qwen 2.5 3B |
| Dashboard | Streamlit |
| Backend API | FastAPI |
| Database | SQLite |
| Testing | pytest, Playwright |

## Architecture Overview

1. **Telemetry Input:** Collect or generate server telemetry.
2. **ML Analysis:** Process telemetry through the existing anomaly-detection and health-scoring pipeline.
3. **Risk Assessment:** Evaluate anomalies and classify operational risk.
4. **AI Diagnostics:** Generate incident explanations and investigation recommendations.
5. **Safety Controls:** Apply diagnostic-output safeguards and retain operator oversight.
6. **Presentation and API:** Display results in the dashboard and expose supported functionality through the REST API.

## Running the Project

### Streamlit Dashboard

From the project root, activate the configured Python environment and run:

```powershell
python -m streamlit run app/dashboard/dashboard_main.py
```

### FastAPI Backend

Use the repository's configured API startup command. When using the existing `run_api.py` entry point:

```powershell
python run_api.py
```

Open the API documentation at `http://localhost:8000/docs` when the backend is running on the default port.

### Local AI Model

Install and start Ollama, then ensure the configured model is available:

```powershell
ollama list
```

The project uses `qwen2.5:3b` for local inference when configured. Follow the repository's setup instructions for model installation and environment variables.

## Safety and Limitations

- Anomaly simulation uses synthetic telemetry rather than deliberately destabilizing the host machine.
- AI-generated recommendations are advisory and require operator review.
- Deterministic fallback diagnostics are used when the AI service is unavailable.
- AI-generated diagnoses do not replace the authoritative machine-learning health and risk calculations.
- Actual production failure prediction accuracy depends on telemetry quality, model validation, and representative operational data.

## Development and Testing

Run the regression suite from the project root:

```powershell
python -m pytest -q
```

Run the existing Playwright end-to-end tests using the Python environment and browser configuration supported by the repository.

Refer to the repository's README and project documentation for setup instructions, configuration, test results, and implementation details.

## Project Repository

[[SentinelAI on GitHub](https://github.com/andhony07/AI-Based-Server-Health-Monitoring)](https://github.com/andhony07/AI-Based-Server-Health-Monitoring)

SentinelAI is intended as a demonstration of machine-learning-based monitoring, local AI-assisted diagnostics, and safer operational investigation workflows.