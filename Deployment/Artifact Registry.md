It is a Google's Docker Registry

Firstly select project from [[GCP Localization]]

1)  BUILD ARTIFACT REGISTRY
```
gcloud services enable artifactregistry.googleapis.com
```

2) Create Repo
```
gcloud artifacts repositories create devcompass \
  --repository-format=docker \
  --location=asia-south2 \
  --description="Docker repo for DevCompass"
```

3) BUILD DOCKER IMAGE LOCALLY
```
docker build -t devcompass .
```

4) TAG IMAGE FOR ARTIFACT REGISTRY
```docker tag devcompass \
asia-south2-docker.pkg.dev/deployment-492603/devcompass/devcompass:latest
```

5) AUTHENTICATE DOCKER WITH GCP
```
gcloud auth configure-docker asia-south2-docker.pkg.dev
```

6) PUSH IMAGE
```
docker push asia-south2-docker.pkg.dev/deployment-492603/devcompass/devcompass:latest
```
