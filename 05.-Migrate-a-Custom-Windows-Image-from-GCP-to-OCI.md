# 🔄 Migrate a Custom Windows Image from GCP to OCI

## 1. Export the Custom Image from GCP

### Step 1. Go to GCP Cloud Shell
1. Open **Cloud Shell** in GCP Console.  

### Step 2. Export Image to Cloud Storage
Run:
```
gcloud compute images export \
  win-hub-custom-img \
  --destination-uri gs://bucket-server-gcp/win-hub-custom-img.vhd
```