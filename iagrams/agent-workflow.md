flowchart TD
    A[Infrastructure Alert Received]
    B[AI Agent Reads Alert]
    C[Analyze Monitoring Information]
    D[Identify Potential Problem]
    E[Prepare Incident Report]
    F[Recommend Troubleshooting Steps]
    G{Human Engineer Review}
    H[Approve or Reject Recommendation]
    I[Incident Report Completed]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
