# Hosting Solution

We are utilizing Google Cloud Platform's App Engine to run the Node.js server that will serve the Angular SPA and the API for the web application.

# Config Files

The current implementation is running on the App Engine flex environment (see [Normal vs. Flex](https://cloud.google.com/appengine/docs/the-appengine-environments)) being served at https://fjlrs.com (Fay Jones Lab Request System).

`app.yaml` describes what the compute instance looks like. This is minimal, and I want to save on computing hours so this is a pretty micro instance. We can scale as needed with a simple change and then `gcloud app deploy` to update. 
```
# Settings for GCP app engine

runtime: nodejs
env: flex

manual_scaling:
  instances: 1
resources:
  cpu: 0.5
  memory_gb: 0.5
  disk_size_gb: 10
```

# Deploying To GCP

Must have [SDK](https://cloud.google.com/sdk/docs/quickstart-windows) installed.

```
# After merges on master branch, ready to deploy
# Run production angular build
ng build --prod
# This will place production output files @ `/backend/angular`

# after running `gcloud init` and logging in w/ my GCP admin account
gcloud app deploy

# will take like 15 minutes to re-build the container and update the network traffic
```