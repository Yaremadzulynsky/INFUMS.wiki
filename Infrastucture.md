# Infrastructure Overview

This document provides an overview of the infrastructure setup for deploying the application to Google Cloud Run using Terraform / CDKTF.

## How the Infrastructure Interacts

The infrastructure leverages Google Cloud services and is managed using Terraform with CDKTF. The CI/CD pipeline is orchestrated through GitHub Actions, ensuring automated and reliable deployments. Here's a high-level interaction flow:

1. **GitHub Actions**: Triggers on code changes in the repository.
2. **Google Workload Identity Federation (WIF)**: Authenticates GitHub Actions to Google Cloud without needing to manage long-lived service account keys.
3. **Docker**: Builds and pushes the application container to Google Artifact Registry.
4. **Terraform with CDKTF**: Deploys the container to Google Cloud Run, manages IAM policies, and outputs the service URL.

The workflow ensures secure, efficient, and automated deployment processes.

## Components

### Terraform Stack

The Terraform stack is defined in a TypeScript file using the CDKTF. Below is a brief explanation of each component in the stack:

1. **Google Provider**:
    - This sets up the Google Cloud provider with the necessary region, zone, project ID, and access token.
    - Example:
      \`\`\`typescript
      new GoogleProvider(this, "GoogleAuth", {
        region: region,
        zone: region + "-c",
        project: projectId,
        accessToken: gcpToken,
      });
      \`\`\`

2. **Cloud Run Service**:
    - This defines the Cloud Run service with the specified container image and environment variables.
    - Example:
      \`\`\`typescript
      const cloudrunsvcapp = new CloudRunService(this, "GcpCDKCloudrunsvc", {
        location: region,
        name: "gcpcdktfcloudrunsvc2020",
        template: {
          spec: {
            containers: [
              {
                ports: [{ containerPort: 3000 }],
                image: imageURI,
                env: [
                ],
              },
            ],
          },
        },
      });
      \`\`\`

3. **IAM Policy**:
    - This sets up the IAM policy for the Cloud Run service, allowing all users to invoke the service.
    - Example:
      \`\`\`typescript
      const policy_data = new DataGoogleIamPolicy(this, "datanoauth", {
        binding: [
          {
            role: "roles/run.invoker",
            members: ["allUsers"],
          },
        ],
      });

      new CloudRunServiceIamPolicy(this, "runsvciampolicy", {
        location: region,
        project: cloudrunsvcapp.project,
        service: cloudrunsvcapp.name,
        policyData: policy_data.policyData,
      });
      \`\`\`

4. **Terraform Outputs**:
    - This outputs the URL of the deployed Cloud Run service.
    - Example:
      \`\`\`typescript
      new TerraformOutput(this, "cdktfcloudrunUrl", {
        value: "${" + cloudrunsvcapp.fqn + ".status[0].url}",
      });

      new TerraformOutput(this, "cdktfcloudrunUrlN", {
        value: cloudrunsvcapp.status.get(0).url,
      });
      \`\`\`

### CI/CD Pipeline

The CI/CD pipeline is defined using GitHub Actions. Below is a brief explanation of the steps involved:

1. **Checkout Code**:
    - This step checks out the code from the GitHub repository.
    - Example:
      \`\`\`yaml
      - name: Checkout
        uses: actions/checkout@v2
      \`\`\`

2. **Google Auth**:
    - This step authenticates with Google Cloud using the provided service account.
    - Example:
      \`\`\`yaml
      - name: Google Auth
        id: auth
        uses: "google-github-actions/auth@v1"
        with:
          token_format: "access_token"
          workload_identity_provider: "\${{ secrets.WIF_PROVIDER }}"
          service_account: "\${{ secrets.WIF_SERVICE_ACCOUNT }}"
      \`\`\`

3. **Docker Build and Push**:
    - This step builds the Docker image and pushes it to Google Artifact Registry.
    - Example:
      \`\`\`yaml
      - name: Build and Push Container
        run: |-
          docker build --platform=linux/amd64 \\
            --build-arg NEXT_PUBLIC_FIREBASE_CONFIG="\${{ secrets.FIREBASE_CONFIG }}" \\
            --build-arg NEXT_PUBLIC_GOOGLE_MAPS_API_KEY="\${{ secrets.GOOGLE_MAPS_API_KEY }}" \\
            -t "\${{ env.GAR_LOCATION }}-docker.pkg.dev/\${{ env.PROJECT_ID }}/\${{ env.SERVICE }}/\${{ env.SERVICE }}:\${{ github.sha }}" ./
          docker push "\${{ env.GAR_LOCATION }}-docker.pkg.dev/\${{ env.PROJECT_ID }}/\${{ env.SERVICE }}/\${{ env.SERVICE }}:\${{ github.sha }}"
      \`\`\`

4. **Deploy with CDKTF**:
    - This step deploys the infrastructure using CDKTF.
    - Example:
      \`\`\`yaml
      - name: Deploy with CDKTF
        run: |
          cdktf deploy --auto-approve
      \`\`\`

### Environment Variables

The pipeline uses several environment variables which are configured using GitHub secrets. Below are the required variables:

- \`PROJECT_ID\`: Google Cloud project ID.
- \`GAR_LOCATION\`: Google Artifact Registry location.
- \`SERVICE\`: Cloud Run service name.
- \`REGION\`: Cloud Run service region.
- \`WIF_PROVIDER\`: Workload Identity Federation provider.
- \`WIF_SERVICE_ACCOUNT\`: Workload Identity Federation service account.
- \`GOOGLE_MAPS_API_KEY\`: Google Maps API key.
- \`TF_TOKEN\`: Terraform Cloud token.

### Output

The final output of the deployment will be the URL of the Cloud Run instance, accessible via HTTPS. This URL is provided as a Terraform output and can be found in the GitHub Actions logs after a successful deployment.

\`\`\`typescript
new TerraformOutput(this, "cdktfcloudrunUrl", {
  value: "\${" + cloudrunsvcapp.fqn + ".status[0].url}",
});
\`\`\`

This URL points to the live instance of your application running on Google Cloud Run. However, it can also be accessed from https://www.projectinfums.com/, a static link that points to the Cloud Run instance as well.

## Conclusion

This infrastructure setup allows for a seamless CI/CD pipeline using GitHub Actions, Docker, and Terraform. By leveraging these tools, I have set up reliable and automated deployments to Google Cloud Run.