<html>
<body>
<!--StartFragment--><h1><span>Deployment</span></h1><p><span>Cool Mugs is deployed as a single service using Google Cloud Run. The React frontend and Express backend are packaged together in one Docker container.</span></p><h2><span>Live Website</span></h2><p><a href="https://coolmugs-54309975415.us-west1.run.app"><span>https://coolmugs-54309975415.us-west1.run.app</span></a></p><h2><span>1. Google Cloud Services</span></h2><p><span>The deployment uses:</span></p><ul><li><p><strong><span>Google Cloud Run:</span></strong><span> Hosts the application.</span></p></li><li><p><strong><span>Google Cloud Build:</span></strong><span> Builds the Docker image remotely.</span></p></li><li><p><strong><span>Artifact Registry:</span></strong><span> Stores the Docker image.</span></p></li><li><p><strong><span>Secret Manager:</span></strong><span> Stores sensitive environment variables.</span></p></li><li><p><strong><span>MongoDB Atlas:</span></strong><span> Stores products, users, and orders.</span></p></li></ul><h2><span>2. Docker Configuration</span></h2><p><span>The project includes a root-level </span><code><span>Dockerfile</span></code><span>.</span></p><p><span>The Docker build uses two stages:</span></p><ol start="1"><li><p><span>Builds the React frontend using Node.js and Vite.</span></p></li><li><p><span>Installs the Express backend dependencies and copies the built frontend into the final image.</span></p></li></ol><p><span>Express serves both the API and the React application.</span></p><p><span>The container listens on port 8080 in production.</span></p><h2><span>3. Build the Docker Image</span></h2><p><span>From the repository root, run:</span></p><pre><code><span>gcloud builds submit --tag us-west1-docker.pkg.dev/coolmugs-cs351-2026/coolmugs-repo/coolmugs</span></code></pre><p><span>Cloud Build creates the image and stores it in Artifact Registry.</span></p><h2><span>4. Environment Variables and Secrets</span></h2><p><span>The application uses the following environment variables:</span></p>
Variable | Purpose
-- | --
MONGODB_URI | MongoDB Atlas connection string.
MONGODB_DB | Database name (coolmugs).
SESSION_SECRET | Express session signing secret.
NODE_ENV | Set to production for deployment.
PORT | Port supplied by Cloud Run.

<p><span>The MongoDB URI and session secret are stored in Google Cloud Secret Manager rather than hardcoded into the application or Docker image.</span></p><h2><span>5. Deploy to Cloud Run</span></h2><p><span>Run the following command from the repository root:</span></p><pre><code><span>gcloud run deploy coolmugs --image=us-west1-docker.pkg.dev/coolmugs-cs351-2026/coolmugs-repo/coolmugs --region=us-west1 --platform=managed --allow-unauthenticated --max=1 --set-env-vars="MONGODB_DB=coolmugs,NODE_ENV=production" --set-secrets="MONGODB_URI=coolmugs-mongodb-uri:latest,SESSION_SECRET=coolmugs-session-secret:latest"</span></code></pre><p><span>This deploys the image to the </span><code><span>us-west1</span></code><span> region and connects the application to MongoDB Atlas through Secret Manager.</span></p><p><span>The maximum instance count is limited to one because the project uses Express's in-memory session store.</span></p><h2><span>6. Verify the Deployment</span></h2><p><span>After deployment, open the live website:</span></p><p><a href="https://coolmugs-54309975415.us-west1.run.app"><span>https://coolmugs-54309975415.us-west1.run.app</span></a></p><p><span>Verify that:</span></p><ul><li><p><span>The homepage loads.</span></p></li><li><p><span>Products appear correctly.</span></p></li><li><p><span>Users can log in.</span></p></li><li><p><span>Cart operations work.</span></p></li><li><p><span>Checkout creates an order.</span></p></li><li><p><span>Order history displays completed orders.</span></p></li></ul><h2><span>7. Updating the Deployment</span></h2><p><span>When application code changes:</span></p><ol start="1"><li><p><span>Build a new Docker image using Cloud Build.</span></p></li><li><p><span>Deploy the updated image to the existing Cloud Run service.</span></p></li><li><p><span>Open the live website and test the changes.</span></p></li></ol><p></p><!--EndFragment-->
</body>
</html># Deployment

Cool Mugs is deployed as a single service using Google Cloud Run. The React frontend and Express backend are packaged together in one Docker container.

## Live Website

https://coolmugs-54309975415.us-west1.run.app/

## 1. Google Cloud Services

The deployment uses:

- **Google Cloud Run:** Hosts the application.
- **Google Cloud Build:** Builds the Docker image remotely.
- **Artifact Registry:** Stores the Docker image.
- **Secret Manager:** Stores sensitive environment variables.
- **MongoDB Atlas:** Stores products, users, and orders.

## 2. Docker Configuration

The project includes a root-level `Dockerfile`.

The Docker build uses two stages:

1. Builds the React frontend using Node.js and Vite.
2. Installs the Express backend dependencies and copies the built frontend into the final image.

Express serves both the API and the React application.

The container listens on port 8080 in production.

## 3. Build the Docker Image

From the repository root, run:

```powershell
gcloud builds submit --tag us-west1-docker.pkg.dev/coolmugs-cs351-2026/coolmugs-repo/coolmugs
```

Cloud Build creates the image and stores it in Artifact Registry.

## 4. Environment Variables and Secrets

The application uses the following environment variables:

| Variable | Purpose |
|---|---|
| `MONGODB_URI` | MongoDB Atlas connection string. |
| `MONGODB_DB` | Database name (`coolmugs`). |
| `SESSION_SECRET` | Express session signing secret. |
| `NODE_ENV` | Set to `production` for deployment. |
| `PORT` | Port supplied by Cloud Run. |

The MongoDB URI and session secret are stored in Google Cloud Secret Manager rather than hardcoded into the application or Docker image.

## 5. Deploy to Cloud Run

Run the following command from the repository root:

```powershell
gcloud run deploy coolmugs --image=us-west1-docker.pkg.dev/coolmugs-cs351-2026/coolmugs-repo/coolmugs --region=us-west1 --platform=managed --allow-unauthenticated --max=1 --set-env-vars="MONGODB_DB=coolmugs,NODE_ENV=production" --set-secrets="MONGODB_URI=coolmugs-mongodb-uri:latest,SESSION_SECRET=coolmugs-session-secret:latest"
```

This deploys the image to the `us-west1` region and connects the application to MongoDB Atlas through Secret Manager.

The maximum instance count is limited to one because the project uses Express's in-memory session store.

## 6. Verify the Deployment

After deployment, open the live website:

https://coolmugs-54309975415.us-west1.run.app/

Verify that:

- The homepage loads.
- Products appear correctly.
- Users can log in.
- Cart operations work.
- Checkout creates an order.
- Order history displays completed orders.

## 7. Updating the Deployment

When application code changes:

1. Build a new Docker image using Cloud Build.
2. Deploy the updated image to the existing Cloud Run service.
3. Open the live website and test the changes.