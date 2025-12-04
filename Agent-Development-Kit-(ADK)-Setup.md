1. Create a service account and assign it Project Owner role
1. Create a private key for this service account and save it in a safe place
1. Download and install the Google Cloud SDK from [this link](https://docs.cloud.google.com/sdk/docs/install-sdk)
1. Authenticate to the Google Cloud SDK (run `gcloud init`)
1. Create and activate your python virtual environment
1. Clone the sample agent from [this repo](https://github.com/cs378-fall2025/snippets/tree/main/final_project)
1. Install the python packages: `pip install -r final_project/adk/requirements.txt`
1. Set these environment variables:

```
export PROJECT_ID="your-project"
export GOOGLE_APPLICATION_CREDENTIALS="path-to-your-private-key.json"
gcloud auth application-default login
gcloud auth application-default set-quota-project $PROJECT_ID
gcloud config set project $PROJECT_ID
gcloud config get project
```

1. Open `adk/qna_agent/.env` and edit the project and dataset details. Don't change the region from `global` as that is the only region that the Conversational Analytics API is available in, as of 12/04/25. 
1. Navigate to the adk folder and run the agent with the command `adk web`