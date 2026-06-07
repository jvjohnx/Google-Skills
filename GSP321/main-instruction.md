## GSP321
https://www.skills.google/course_templates/625/labs/464390

# Task 1. Create development VPC manually

Create a VPC called griffin-dev-vpc with the following subnets only:

griffin-dev-wp IP address block: 192.168.16.0/20
griffin-dev-mgmt IP address block: 192.168.32.0/20


```bash
# Set your environment variables for easy deployment
export REGION=us-east1
export ZONE=us-east1-c

# Attempt to create the dev VPC if it doesn't exist
gcloud compute networks create griffin-dev-vpc --subnet-mode=custom 2>/dev/null

# Create the dev subnets (ignoring errors if pre-created by the lab setup)
gcloud compute networks subnets create griffin-dev-wp \
    --network=griffin-dev-vpc --region=$REGION --range=192.168.16.0/20 2>/dev/null

gcloud compute networks subnets create griffin-dev-mgmt \
    --network=griffin-dev-vpc --region=$REGION --range=192.168.32.0/20 2>/dev/null
```
---------------------------
# Task 2: Create Production VPC Manually

This maps back to your earlier objective. This creates the production network layout entirely from scratch inside your designated us-east1 region:

```bash
# Create the custom production VPC
gcloud compute networks create griffin-prod-vpc --subnet-mode=custom

# Create the production WordPress subnet
gcloud compute networks subnets create griffin-prod-wp \
    --network=griffin-prod-vpc \
    --region=$REGION \
    --range=192.168.48.0/20

# Create the production Management subnet
gcloud compute networks subnets create griffin-prod-mgmt \
    --network=griffin-prod-vpc \
    --region=$REGION \
    --range=192.168.64.0/20

```
----------------------

# Task 3: Create the Bastion Host (Dual-Network)

You need to provision a single bastion instance named griffin-bastion that bridges both the development management subnet and production management subnet, utilizing cost-effective e2-medium sizing:

```bash
gcloud compute instances create griffin-bastion \
    --zone=$ZONE \
    --machine-type=e2-medium \
    --network-interface=subnet=griffin-dev-mgmt \
    --network-interface=subnet=griffin-prod-mgmt

# Create firewall rules allowing you to access the bastion via IAP / SSH
gcloud compute firewall-rules create griffin-dev-mgmt-allow-ssh \
    --network=griffin-dev-vpc \
    --allow=tcp:22

gcloud compute firewall-rules create griffin-prod-mgmt-allow-ssh \
    --network=griffin-prod-vpc \
    --allow=tcp:22

```

--------------------------
# Task 4: Create Development Cloud SQL Instance
## 1. Create a MySQL Cloud SQL Instance called griffin-dev-db in REGION.
We need to spin up a cost-effective MySQL instance named griffin-dev-db in our region. Run this block in your Cloud Shell:

```bash
# Create the Cloud SQL Instance (using a cost-effective tier)
gcloud sql instances create griffin-dev-db \
    --database-version=MYSQL_5_7 \
    --tier=db-f1-micro \
    --region=us-east1 \
    --root-password=gcp-wordpress-pass

# Create the WordPress database inside the instance
gcloud sql databases create wordpress \
    --instance=griffin-dev-db
```

## 2. Connect to the instance and run the following SQL commands to prepare the WordPress environment:


```bash
#connect to DB
gcloud sql connect griffin-dev-db --user=root --quiet
#username=root
#password=gcp-wordpress-pass
```

```sql
CREATE DATABASE wordpress;
CREATE USER "wp_user"@"%" IDENTIFIED BY "stormwind_rules";
GRANT ALL PRIVILEGES ON wordpress.* TO "wp_user"@"%";
FLUSH PRIVILEGES;
```
username=wp_user
password=stormwind_rules
--------------------
# Task 5: Create GKE Cluster in Development VPC

We will deploy a cost-effective Kubernetes cluster named griffin-dev-gke inside the us-east1-c zone. By setting it to 2 nodes using e2-medium, we satisfy the monitoring team's strict limits.

```bash
# Create the GKE cluster targeting the dev WordPress subnet
gcloud container clusters create griffin-dev-gke \
    --zone=us-east1-c \
    --num-nodes=2 \
    --machine-type=e2-medium \
    --network=griffin-dev-vpc \
    --subnetwork=griffin-dev-wp \
    --enable-cloud-monitoring
```

## Task 6, you need to copy the configuration files
Copy the configuration files, inject the required database secrets, generate the Service Account key for the Cloud SQL proxy, and apply the environment configurations to the GKE cluster.

###  Step 1: Fetch the Kubernetes Credentials
Fetch the Kubernetes CredentialsFirst, tell your terminal to communicate with your newly created griffin-dev cluster:

```bash
gcloud container clusters get-credentials griffin-dev --zone=us-east1-c
```

### Step 2: Copy the Lab Files
Copy all the provided configuration templates from the Google Cloud Storage bucket into your workspace:
```bash
gsutil cp -r gs://spls/gsp321/wp-k8s/* .
```
### Step 3: Configure wp-env.yaml with the Secrets
Before applying the file, you must replace the default placeholder credentials inside wp-env.yaml with the exact values from Task 4 (wp_user and stormwind_rules).Run these commands to automate the find-and-replace edit without needing a manual text editor:


```bash
sed -i 's/username_goes_here/wp_user/g' wp-env.yaml
sed -i 's/password_goes_here/stormwind_rules/g' wp-env.yaml
```

### Step 4: Complete the Rest of Task 6

```bash
# 1. Generate the key file using your exact project ID , use the projectID from the console
gcloud iam service-accounts keys create key.json \
    --iam-account=cloud-sql-proxy@qwiklabs-gcp-04-abf6a2acc824.iam.gserviceaccount.com

# 2. Upload the key file as the required secret
kubectl create secret generic cloudsql-instance-credentials \
    --from-file key.json
```

## Task 7,  Bring up WordPress application
we need to fetch your Cloud SQL instance's unique connection name, automatically inject it into the wp-deployment.yaml file, and then apply both the deployment and service configurations to bring your WordPress application online.

Run the following step-by-step commands in your Cloud Shell terminal to execute this perfectly:

### Step 1: Retrieve and Save your Cloud SQL Instance Connection Name
```bash
export SQL_CONN_NAME=$(gcloud sql instances describe griffin-dev-db --format="value(connectionName)")
echo $SQL_CONN_NAME
```
(Verify that the printed output matches the format: qwiklabs-gcp-04-abf6a2acc824:us-east1:griffin-dev-db).
### Step 2: Inject the Connection Name into wp-deployment.yaml
Run this sed command to find the YOUR_SQL_INSTANCE placeholder inside the file and replace it with your actual connection name:

```bash
sed -i "s/YOUR_SQL_INSTANCE/$SQL_CONN_NAME/g" wp-deployment.yaml
```

### Step 3: Deploy WordPress to the Cluster
Apply the updated deployment manifest to spin up your WordPress app and its Cloud SQL Auth Proxy sidecar container:
```bash
kubectl apply -f wp-deployment.yaml
```

### Step 4: Expose the Application via a Load Balancer Service
Apply the service manifest to provision an external HTTP Load Balancer so you can access the setup page:
```bash
kubectl apply -f wp-service.yaml
```
### Step 5: Verify the External IP Address
The Load Balancer takes about 1 to 2 minutes to provision a public IP address. Run this command to watch your service come online:
```bash
kubectl get svc wordpress --watch
```
## Task 8: Enable monitoring,
you must configure an Uptime Check within Google Cloud Monitoring that targets your newly provisioned WordPress external IP address.Since this task is handled completely inside the Cloud Console UI rather than the terminal, follow these step-by-step instructions:

### Step 1: Find the External IP Address
```bash
kubectl get svc wordpress --format="value(status.loadBalancer.ingress[0].ip)"
```

### Step 2:
Navigate to Uptime ChecksIn the Google Cloud Console, click the Navigation menu (three horizontal lines in the top left).Hover over Monitoring and select Uptime checks.At the top of the Uptime checks dashboard, click ➕ Create Uptime Check.

### Step 3:
Configure the Check ParametersFill out the creation form exactly as follows:Protocol: Leave it as HTTP.Resource Type: Change this from URL to Instance.Applies To: Select Single (this allows you to target a raw IP).IP Address: Paste the External IP address you copied from Step 1.Path: Leave it as / (or index.php).Check Frequency: Set it to 1 minute (recommended for rapid lab verification).

### Step 4:
Finalize and TestClick Next to skip through the Response Validation and Alerting steps (leaving them as default).Give your Uptime Check a clear title, such as griffin-wp-monitor.Click the Test button at the bottom of the pane to verify that Google Cloud can successfully reach your site (it should return a green checkmark/status code 200).Click Create to save your configurations.

## Task 9: Provide access for an additional engineer
you need to grant the Editor role to the second user account provided by Qwiklabs.
Since you need the exact email address of that second account, you will find it in the Qwiklabs panel on the left side of your screen listed as User 2 or Username 2.Run the following command in your Cloud Shell terminal to grant the permission immediately (make sure to replace YOUR_USER2_EMAIL with that second email address from your left panel):

```bash
gcloud projects add-iam-policy-binding $GOOGLE_CLOUD_PROJECT \
    --member="user:YOUR_USER2_EMAIL" \
    --role="roles/editor"

# 
gcloud projects add-iam-policy-binding qwiklabs-gcp-04-abf6a2acc824 \
--member="user:student-00-daed9cea89dc@qwiklabs.net" \
--role="roles/editor"
```