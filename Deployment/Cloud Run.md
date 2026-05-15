First of all, have the project in  [[Artifact Registry]]

Then deploy the tagged  container on Cloud Run
```
gcloud run deploy devcompass \
  --image asia-south2-docker.pkg.dev/deployment-492603/devcompass/devcompass:latest \
  --region asia-south2 \
  --allow-unauthenticated
```

## Set Up Secret Manager (ENVs for Production)
On Google Cloud Secret Manager

1) Enable
```
gcloud services enable secretmanager.googleapis.com
```

2) Create Secrets
```
echo -n "value" | gcloud secrets create DATABASE_URL --data-file=-
```

3) Attach to Cloud Run
```
--update-secrets DATABASE_URL=DATABASE_URL:latest
```

4) Allow Cloud Run to read Secrets
```
gcloud projects add-iam-policy-binding deployment-492603 \
  --member="serviceAccount:PROJECT_NUMBER-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

5) Set runtime environment variables
```
--set-env-vars \
BETTER_AUTH_URL=https://your-cloud-run-url,\
NODE_ENV=production
```

6) Final manual Deploy Command
```
gcloud run deploy devcompass \
  --image asia-south2-docker.pkg.dev/deployment-492603/devcompass/devcompass:latest \
  --region asia-south2 \
  --allow-unauthenticated \
  --update-secrets \
DATABASE_URL=DATABASE_URL:latest,\
GOOGLE_CLIENT_ID=GOOGLE_CLIENT_ID:latest,\
GOOGLE_CLIENT_SECRET=GOOGLE_CLIENT_SECRET:latest,\
GITHUB_CLIENT_ID=GITHUB_CLIENT_ID:latest,\
GITHUB_CLIENT_SECRET=GITHUB_CLIENT_SECRET:latest,\
GITHUB_PAT=GITHUB_PAT:latest,\
UPSTASH_REDIS_REST_URL=UPSTASH_REDIS_REST_URL:latest,\
UPSTASH_REDIS_REST_TOKEN=UPSTASH_REDIS_REST_TOKEN:latest,\
BETTER_AUTH_SECRET=BETTER_AUTH_SECRET:latest \
 --set-env-vars BETTER_AUTH_URL=https://devcompass-646631360771.asia-south2.run.app,NODE_ENV=production
```
