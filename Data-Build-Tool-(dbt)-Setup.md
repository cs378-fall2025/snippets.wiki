Follow this guide to set up your dbt environment for this class. 

### Part 1: Install dbt
1. Create a dbt folder on your local machine
1. Download and open VS Code 
1. In VS Code, open a terminal and navigate to your dbt folder
1. Create a python virtual environment: `python3 -m venv dbt-env` 
1. Activate your virtual environment: `source dbt-env/bin/activate`
1. Install dbt core and the bigquery driver: `pip install dbt-bigquery`
1. Check your install: `dbt --version`

```
(dbt-env) $ dbt --version
Core:
  - installed: 1.11.0-b3
  - latest:    1.10.13   - Ahead of latest version!

Plugins:
  - bigquery: 1.10.2 - Up to date!


(dbt-env) $
```
Note: if you get an error, you probably don't have the right version of python installed. As of this writing, the driver works with python versions 3.11 - 3.13.   

### Part 2: Create a service account 
1. From the GCP console, go to IAM & Admin
1. From the left-hand menu, select Service Accounts
1. Click on create service account and fill out the form
1. Service account name: `dbt-user` (or something similar)
1. Click Create & Continue
1. Role: BigQuery Admin
1. Click Continue
1. Click Done
1. Click on the three dots under Actions and choose manage keys
1. Click add key and create new key
1. Download the key as json
1. Click Create and save the key in your dbt folder as `cs378-fa2025.json`

Part 3: Create dbt project
1. Back in VS Code, open your terminal and make sure you are in the dbt folder and your virtual environment is active 
1. `dbt init jaffle_shop` 
1. Enter `1` for bigquery
1. Enter `2` for service_account
1. Enter the path to your keyfile when prompted. For example, `/Users/scohen/UTCS/378/dbt/cs378-fa2025.json`
1. Enter your project id. If you don't know it, open the GCP Console and copy the project id that shows up on the Welcome page
1. Enter `jaffle_shop` for the dataset  
1. Enter `1` for number of threads
1. Accept the default value for the `job_execution_timeout_seconds` (300)
1. Enter `1` for US

### Part 3: Test your dbt configuration (once per person)
1. `cd jaffle_shop`
1. `dbt debug`

The output from dbt debug should look like this:
```
(dbt-env) $ dbt debug
19:52:40  Running with dbt=1.11.0-b3
19:52:40  dbt version: 1.11.0-b3
19:52:40  python version: 3.11.9
19:52:40  python path: /Users/scohen/UTCS/378/dbt/dbt-env/bin/python
19:52:40  os info: macOS-15.7.1-x86_64-i386-64bit
19:52:45  Using profiles dir at /Users/scohen/.dbt
19:52:45  Using profiles.yml file at /Users/scohen/.dbt/profiles.yml
19:52:45  Using dbt_project.yml file at /Users/scohen/UTCS/378/dbt/jaffle_shop/dbt_project.yml
19:52:45  adapter type: bigquery
19:52:45  adapter version: 1.10.2
19:52:45  Configuration:
19:52:45    profiles.yml file [OK found and valid]
19:52:45    dbt_project.yml file [OK found and valid]
19:52:45  Required dependencies:
19:52:45   - git [OK found]

19:52:45  Connection:
19:52:45    method: service-account
19:52:45    database: cs378-fa2025
19:52:45    execution_project: cs378-fa2025
19:52:45    schema: jaffle_shop
19:52:45    location: US
19:52:45    priority: interactive
19:52:45    maximum_bytes_billed: None
19:52:45    impersonate_service_account: None
19:52:45    job_retry_deadline_seconds: None
19:52:45    job_retries: 1
19:52:45    job_creation_timeout_seconds: None
19:52:45    job_execution_timeout_seconds: 300
19:52:45    timeout_seconds: 300
19:52:45    client_id: None
19:52:45    token_uri: None
19:52:45    compute_region: None
19:52:45    dataproc_cluster_name: None
19:52:45    gcs_bucket: None
19:52:45    dataproc_batch: None
19:52:45  Registered adapter: bigquery=1.10.2
19:52:47    Connection test: [OK connection ok]

19:52:47  All checks passed!
(dbt-env) $ 
```

### Part 4: Update profiles.yml 
1. Go to your home directory and look for a `.dbt` folder which has an `profiles.yml` file in it.
1. Open `profiles.yml` for editing 
1. Update the location field from `US` to `us-central1`
1. Save the file


### Part 5: Run the dbt project 
1. Go back your `jaffle_shop/models/example` folder_ 
1. `cd jaffle_shop`
1. `dbt run`

The previous command runs the scripts in the models folder. The output should look similar to:
```
(dbt-env) $ dbt run
22:01:37  Running with dbt=1.11.0-b3
22:01:42  Registered adapter: bigquery=1.10.2
22:01:42  Unable to do partial parsing because saved manifest not found. Starting full parse.
22:01:44  Found 2 models, 4 data tests, 508 macros
22:01:44  
22:01:44  Concurrency: 1 threads (target='dev')
22:01:44  
22:01:46  1 of 2 START sql table model jaffle_shop.my_first_dbt_model .................... [RUN]
22:01:48  1 of 2 OK created sql table model jaffle_shop.my_first_dbt_model ............... [CREATE TABLE (2.0 rows, 0 processed) in 2.43s]
22:01:48  2 of 2 START sql view model jaffle_shop.my_second_dbt_model .................... [RUN]
22:01:49  2 of 2 OK created sql view model jaffle_shop.my_second_dbt_model ............... [CREATE VIEW (0 processed) in 1.08s]
22:01:49  
22:01:49  Finished running 1 table model, 1 view model in 0 hours 0 minutes and 5.60 seconds (5.60s).
22:01:49  
22:01:49  Completed successfully
22:01:49  
22:01:49  Done. PASS=2 WARN=0 ERROR=0 SKIP=0 NO-OP=0 TOTAL=2
```
4. Open BQ Studio and look for the jaffle_shop dataset. It should have two objects in it, a table and a view. <br>


### Part 6: Edit profiles.yml
1. Open `jaffle_shop/dbt_project.yml` and replace the last line of the file from `+materialized: view` to `+materialized: table` 
1. Save the file
1. Re-run `dbt run` 

The output should show two tables instead of a table and view. 

4. Go back to BQ Studio and verify that dbt has replaced the jaffle_shop view with a table. 

### Part 7: Generate dbt documentation for your project
1. `dbt docs generate` 
1. `dbt docs serve --port 8181`

The output should look like this:
```
dbt docs serve --port 8181
15:54:24  Running with dbt=1.11.0-b3
Serving docs at 8181
To access from your browser, navigate to: http://localhost:8181


Press Ctrl+C to exit.
```

1. Open your browser and go to http://localhost:8181
1. After a few seconds, the dbt documentation should show up:
![dbt jaffle shop docs](https://github.com/cs378-fall2025/snippets/blob/main/screenshots/dbt_jaffle_shop_docs.png)
1. Click on the small icon on the green icon on the bottom right-hand corner of the page:
![dbt jaffle shop lineage](https://github.com/cs378-fall2025/snippets/blob/main/screenshots/dbt_jaffle_shop_lineage_graph.png)

If you see the above, you are done with the setup. 
