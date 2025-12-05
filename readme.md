# Goal 

Test bandwidth between your pod network and your kasten profile. 

# Why using kopia for this test 

The first reason is because kopia is our main datamover. But also kopia is portable between different backup profile and that will avoid us to use different tool for different protocol. 

We show two example AWS S3 and Azure blob storage but you can adapt the job [following kopia documentation](https://kopia.io/docs/reference/command-line/common/#commands-to-manipulate-repository).

# Key points analysis

One must distinguish the Kopia bandwidth and the network bandwidth. Kopia process deduplication compression and encryption and the kopia bandwidth will be always lower than the network bandwidth.

Having a good bandwidth between the pod network and the target location profile is often the first limiting parameter but not the only one.

- The storage : the performance of the storage will allow kopia to hash quickly the file. On a fresh clone using file lazy loading I could see the kopia bandwidth multiply by 30 !
- Memory : will be very important for deduplication at rest. Therefore the number of files will have an impact because the more there is file the more we'll need memory to evaluate duplication. 
- CPU : will be important for compression and encryption but is rarely the limiting factor. 

Increasing the value of `paralel` ony make sense if the paramaters above are not already limiting the kopia bandwidth. Using a high paralel without validating the previous parameters may on the contrary have a worse effect.

# Create a big filesystem where deduplication and compression will be limited

```
kubectl create -f create-big-filesystem-job.yaml
```

Check everything work as expected
```
kubectl logs -n test-bandwidth job/create-big-filesystem
```

And wait for the job to complete 
```
kubectl get job -n test-bandwidth
```

# Try a connection from Azure to AWS 

The datamover will execute on Azure but will send the backup on a s3 AWS

```
AWS_ACCESSKEY='<your access key>'
AWS_SECRETKEY='<your secret key>'
AWS_REGION='<your region>'
AWS_BUCKET='<you bucket>'
PREFIX='test-bandwidth-azure-to-aws/'
REPO_PASSWORD='<your password>'

kubectl create secret generic -n test-bandwidth s3-credentials \
  --from-literal=AWS_ACCESS_KEY_ID="$AWS_ACCESSKEY" \
  --from-literal=AWS_SECRET_ACCESS_KEY="$AWS_SECRETKEY" \
  --from-literal=AWS_REGION="$AWS_REGION" \
  --from-literal=AWS_BUCKET="$AWS_BUCKET" \
  --from-literal=AWS_PREFIX="$PREFIX" \
  --from-literal=KOPIA_PASSWORD="$REPO_PASSWORD"
```

Adapt this to your kasten version and create a job that will create the repository and a first snapshot:

```
IMAGE=gcr.io/kasten-images/kanister-tools:7.5.10
PARALLEL=8
cat<<EOF | kubectl create -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: bandwidth-test-job
  namespace: test-bandwidth
spec:
  template:
    metadata:
      labels:
        app: bandwidth-tester
    spec:
      restartPolicy: Never
      containers:
      - name: bandwidth-tester
        image: $IMAGE
        command:
        - /bin/bash
        - -c
        - |
          set -e
          
          echo "Creating kopia repository..."
          kopia repository create s3 \
            --bucket=\$AWS_BUCKET \
            --access-key=\$AWS_ACCESS_KEY_ID \
            --secret-access-key=\$AWS_SECRET_ACCESS_KEY \
            --region=\$AWS_REGION \
            --prefix=\$AWS_PREFIX \
            --password=\$KOPIA_PASSWORD
          
          echo "Repository created successfully"
          echo "Starting snapshot creation..."
          echo "Data size:"
          df -h /data
          
          # Run kopia in background and capture its output
          kopia snapshot create /data \
            --parallel=$PARALLEL \
            --progress-update-interval=10s 2>&1 | tee /tmp/kopia-output.log &
          
          KOPIA_PID=\$!
          
          # Monitor the output file for progress every 10 minutes 
          while kill -0 \$KOPIA_PID 2>/dev/null; do
            sleep 600
            echo ""
            echo "=== Progress Update \$(date) ==="
            tail -20 /tmp/kopia-output.log | grep -E "(Snapshotting|hashing|uploaded|estimating)" || echo "Still running..."
            echo ""
          done
          
          # Wait for kopia to finish
          wait \$KOPIA_PID
          KOPIA_EXIT=\$?
          
          echo "=== Final Output ==="
          cat /tmp/kopia-output.log
          
          if [ \$KOPIA_EXIT -ne 0 ]; then
            echo "Snapshot failed with exit code \$KOPIA_EXIT"
            exit \$KOPIA_EXIT
          fi
          
          echo "Snapshot completed successfully"
        env:
        - name: AWS_ACCESS_KEY_ID
          valueFrom:
            secretKeyRef:
              name: s3-credentials
              key: AWS_ACCESS_KEY_ID
        - name: AWS_SECRET_ACCESS_KEY
          valueFrom:
            secretKeyRef:
              name: s3-credentials
              key: AWS_SECRET_ACCESS_KEY
        - name: AWS_REGION
          valueFrom:
            secretKeyRef:
              name: s3-credentials
              key: AWS_REGION
        - name: AWS_BUCKET
          valueFrom:
            secretKeyRef:
              name: s3-credentials
              key: AWS_BUCKET
        - name: AWS_PREFIX
          valueFrom:
            secretKeyRef:
              name: s3-credentials
              key: AWS_PREFIX
        - name: KOPIA_PASSWORD
          valueFrom:
            secretKeyRef:
              name: s3-credentials
              key: KOPIA_PASSWORD
        volumeMounts:
        - name: bandwidth-tester-volume
          mountPath: /data
      volumes:
      - name: bandwidth-tester-volume
        persistentVolumeClaim:
          claimName: big-pvc      
EOF
```

Once the job is finished log it 
```
kubectl logs -n test-bandwidth job/bandwidth-test-job
```

You should get something like this
```
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 \ 8 hashing, 64676 hashed (33.1 GB), 0 cached (0 B), uploaded 33.1 GB, estimated 2.6 TB (1.3%) 12h33m7s left 
=== Progress Update Fri Dec  5 16:30:33 CET 2025 ===
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 \ 8 hashing, 64676 hashed (33.1 GB), 0 cached (0 B), uploaded 33.1 GB, estimated 2.6 TB (1.3%) 12h33m7s left 

 \ 6 hashing, 136131 hashed (69.7 GB), 0 cached (0 B), uploaded 69.7 GB, estimated 2.6 TB (2.7%) 11h51m14s left
=== Progress Update Fri Dec  5 16:30:33 CET 2025 ===
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 \ 6 hashing, 136131 hashed (69.7 GB), 0 cached (0 B), uploaded 69.7 GB, estimated 2.6 TB (2.7%) 11h51m14s left

 \ 0 hashing, 201076 hashed (103 GB), 0 cached (0 B), uploaded 103 GB, estimated 2.6 TB (4.0%) 11h54m27s left    
=== Progress Update Fri Dec  5 16:30:33 CET 2025 ===
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 \ 0 hashing, 201076 hashed (103 GB), 0 cached (0 B), uploaded 103 GB, estimated 2.6 TB (4.0%) 11h54m27s left    

 \ 8 hashing, 260107 hashed (133.2 GB), 0 cached (0 B), uploaded 133.2 GB, estimated 2.6 TB (5.2%) 12h8m21s left 
=== Progress Update Fri Dec  5 16:30:33 CET 2025 ===
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 \ 8 hashing, 260107 hashed (133.2 GB), 0 cached (0 B), uploaded 133.2 GB, estimated 2.6 TB (5.2%) 12h8m21s left 


=== Progress Update Fri Dec  5 16:30:33 CET 2025 ===
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 \ 8 hashing, 260107 hashed (133.2 GB), 0 cached (0 B), uploaded 133.2 GB, estimated 2.6 TB (5.2%) 12h8m21s left 

 / 0 hashing, 305406 hashed (156.4 GB), 0 cached (0 B), uploaded 156.4 GB, estimated 2.6 TB (6.1%) 15h22m3s left 
=== Progress Update Fri Dec  5 16:30:33 CET 2025 ===
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 / 0 hashing, 305406 hashed (156.4 GB), 0 cached (0 B), uploaded 156.4 GB, estimated 2.6 TB (6.1%) 15h22m3s left 

 | 0 hashing, 363866 hashed (186.3 GB), 0 cached (0 B), uploaded 186.4 GB, estimated 2.6 TB (7.3%) 14h50m17s left
=== Progress Update Fri Dec  5 16:30:33 CET 2025 ===
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 | 0 hashing, 363866 hashed (186.3 GB), 0 cached (0 B), uploaded 186.4 GB, estimated 2.6 TB (7.3%) 14h50m17s left

 | 3 hashing, 423235 hashed (216.7 GB), 0 cached (0 B), uploaded 216.8 GB, estimated 2.6 TB (8.5%) 14h24m7s left 
=== Progress Update Fri Dec  5 16:30:33 CET 2025 ===
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 | 3 hashing, 423235 hashed (216.7 GB), 0 cached (0 B), uploaded 216.8 GB, estimated 2.6 TB (8.5%) 14h24m7s left 

 | 8 hashing, 482230 hashed (246.9 GB), 0 cached (0 B), uploaded 247 GB, estimated 2.6 TB (9.6%) 14h2m35s left   
=== Progress Update Fri Dec  5 16:30:33 CET 2025 ===
Snapshotting kanister@bandwidth-test-job-zzdkf:/data ...
 | 8 hashing, 482230 hashed (246.9 GB), 0 cached (0 B), uploaded 247 GB, estimated 2.6 TB (9.6%) 14h2m35s left  
```

We output the upload information every 10 minutes. Here's the bandwidth analysis:

## Bandwidth Analysis (Azure to AWS)

| Interval | Uploaded Start | Uploaded End | Data Transferred | Bandwidth |
|----------|----------------|--------------|------------------|-----------|
| Update 1→2 | 33.1 GB | 69.7 GB | 36.6 GB | **61.0 MB/s** |
| Update 2→3 | 69.7 GB | 103 GB | 33.3 GB | **55.5 MB/s** |
| Update 3→4 | 103 GB | 133.2 GB | 30.2 GB | **50.3 MB/s** |
| Update 4→5 | 133.2 GB | 156.4 GB | 23.2 GB | **38.7 MB/s** |
| Update 5→6 | 156.4 GB | 186.4 GB | 30.0 GB | **50.0 MB/s** |
| Update 6→7 | 186.4 GB | 216.8 GB | 30.4 GB | **50.7 MB/s** |
| Update 7→8 | 216.8 GB | 247 GB | 30.2 GB | **50.3 MB/s** |

**Average bandwidth: 50.9 MB/s**

## Bandwidth Chart

```
 70 MB/s |                                                          
         |                                                          
 60 MB/s | ████████                                                
         | ████████ ███████                                        
 50 MB/s | ████████ ███████ ██████           ██████ ██████ ██████ 
         | ████████ ███████ ██████           ██████ ██████ ██████ 
 40 MB/s | ████████ ███████ ██████           ██████ ██████ ██████ 
         | ████████ ███████ ██████  ████     ██████ ██████ ██████ 
 30 MB/s | ████████ ███████ ██████  ████     ██████ ██████ ██████ 
         | ████████ ███████ ██████  ████     ██████ ██████ ██████ 
 20 MB/s | ████████ ███████ ██████  ████     ██████ ██████ ██████ 
         | ████████ ███████ ██████  ████     ██████ ██████ ██████ 
 10 MB/s | ████████ ███████ ██████  ████     ██████ ██████ ██████ 
         |_________|________|______|______|________|______|_______
            1→2      2→3     3→4    4→5      5→6     6→7    7→8
```

The bandwidth started at **61 MB/s** but stabilized around **38-51 MB/s** for the remaining intervals, with an overall average of **~51 MB/s** for the Azure to AWS connection.

Calculation: `(GB difference × 1024) / 600 seconds = MB/s`


# Try a connection from Azure to Azure

The datamover will execute on Azure and will send the backup to an Azure Storage Account on a blob container

But this time we use a private endpoint inside the AKS cluster and we set up parallel to 16 to see if it makes a real difference.

```
AZURE_STORAGE_ACCOUNT='<your storage account name>'
AZURE_STORAGE_KEY='<your storage account key access>'
AZURE_CONTAINER='<your container>'
PREFIX='test-bandwidth-azure-to-azure/'
REPO_PASSWORD='<your password>'

kubectl create namespace test-bandwidth
kubectl create secret generic -n test-bandwidth azure-credentials \
  --from-literal=AZURE_STORAGE_ACCOUNT="$AZURE_STORAGE_ACCOUNT" \
  --from-literal=AZURE_STORAGE_KEY="$AZURE_STORAGE_KEY" \
  --from-literal=AZURE_CONTAINER="$AZURE_CONTAINER" \
  --from-literal=AZURE_PREFIX="$PREFIX" \
  --from-literal=KOPIA_PASSWORD="$REPO_PASSWORD"
```

Adapt this to your kasten version and create a job that will create the repository and a first snapshot:

```
IMAGE=gcr.io/kasten-images/kanister-tools:7.5.10
PARALLEL=16
cat<<EOF | kubectl create -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: bandwidth-test-job-azure
  namespace: test-bandwidth
spec:
  template:
    metadata:
      labels:
        app: bandwidth-tester-azure
    spec:
      restartPolicy: Never
      containers:
      - name: bandwidth-tester
        image: $IMAGE
        command:
        - /bin/bash
        - -c
        - |
          set -e
          
          echo "Creating kopia repository..."
          kopia repository create azure \
            --container=\$AZURE_CONTAINER \
            --storage-account=\$AZURE_STORAGE_ACCOUNT \
            --storage-key=\$AZURE_STORAGE_KEY \
            --prefix=\$AZURE_PREFIX \
            --password=\$KOPIA_PASSWORD
          
          echo "Repository created successfully"
          echo "Starting snapshot creation..."
          echo "Data size:"
          df -h /data
          
          # Run kopia in background and capture its output
          kopia snapshot create /data \
            --parallel=$PARALLEL \
            --progress-update-interval=10s 2>&1 | tee /tmp/kopia-output.log &
          
          KOPIA_PID=\$!
          
          # Monitor the output file for progress every 10 minutes 
          while kill -0 \$KOPIA_PID 2>/dev/null; do
            sleep 600
            echo ""
            echo "=== Progress Update \$(date) ==="
            tail -20 /tmp/kopia-output.log | grep -E "(Snapshotting|hashing|uploaded|estimating)" || echo "Still running..."
            echo ""
          done
          
          # Wait for kopia to finish
          wait \$KOPIA_PID
          KOPIA_EXIT=\$?
          
          echo "=== Final Output ==="
          cat /tmp/kopia-output.log
          
          if [ \$KOPIA_EXIT -ne 0 ]; then
            echo "Snapshot failed with exit code \$KOPIA_EXIT"
            exit \$KOPIA_EXIT
          fi
          
          echo "Snapshot completed successfully"
        env:
        - name: AZURE_STORAGE_ACCOUNT
          valueFrom:
            secretKeyRef:
              name: azure-credentials
              key: AZURE_STORAGE_ACCOUNT
        - name: AZURE_STORAGE_KEY
          valueFrom:
            secretKeyRef:
              name: azure-credentials
              key: AZURE_STORAGE_KEY
        - name: AZURE_CONTAINER
          valueFrom:
            secretKeyRef:
              name: azure-credentials
              key: AZURE_CONTAINER
        - name: AZURE_PREFIX
          valueFrom:
            secretKeyRef:
              name: azure-credentials
              key: AZURE_PREFIX
        - name: KOPIA_PASSWORD
          valueFrom:
            secretKeyRef:
              name: azure-credentials
              key: KOPIA_PASSWORD
        volumeMounts:
        - name: bandwidth-tester-volume
          mountPath: /data
      volumes:
      - name: bandwidth-tester-volume
        persistentVolumeClaim:
          claimName: big-pvc      
EOF
```

Monitor the job progress:
```
kubectl logs -n test-bandwidth job/bandwidth-test-job-azure -f
```

We don't see a neat difference despite the private link and the value of parrallel 16.


