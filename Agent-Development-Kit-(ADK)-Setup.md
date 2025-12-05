1. Create a service account and assign it the `Owner` role on the project for simplicity*  
1. Create a private key for this service account and save it in a safe place
1. Download and install the Google Cloud SDK from [this link](https://docs.cloud.google.com/sdk/docs/install-sdk)
1. Authenticate to the Google Cloud SDK (run `gcloud init`)
1. Enable the Conversational Analytics API in your project: `gcloud services enable geminidataanalytics.googleapis.com`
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

10. Open `adk/qna_agent/.env` and edit the project and dataset details. Don't change the region from `global` as that is the only region that the Conversational Analytics API is available in, as of 12/04/25. 
11. From the adk folder, run the agent as `adk web`. This should start the Dev UI. 
12. Open a new browser tab and go to http://127.0.0.1:8000
13. Select the qna_agent from the drop-down menu and start interacting with it. 

\* Instead of the Owner role, it would be preferable to give it a more restrictive set of permissions, if you have extra time to tweak them. You want to start with the roles: `Gemini Data Analytics Data Agent Creator`, `BigQuery Data Viewer`, and `BigQuery Job User`. 