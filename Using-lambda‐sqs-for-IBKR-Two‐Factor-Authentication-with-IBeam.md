# Using lambda-sqs for IBKR Two-Factor Authentication with IBeam

## Introduction

This guide explains how to use the lambda-sqs project to handle Interactive Brokers (IBKR) two-factor authentication (2FA) codes when using the IBeam Docker container. This method allows you to automatically receive and process 2FA codes sent via SMS, streamlining the authentication process for the IBKR gateway.

## Prerequisites

- AWS account with necessary permissions
- AWS CLI installed and configured
- SAM CLI installed
- Docker installed
- iPhone with Shortcuts app
- IBeam Docker image

## Setup Process

### 1. Deploy the lambda-sqs Project

1. Clone the [lambda-sqs repository](https://github.com/lazerlabs/lambda_sqs).
2. Follow the deployment instructions in the repository's README.md file.

### 2. Configure iPhone Shortcut

Set up an iPhone shortcut as shown in the provided screenshots:

![IMG_6419](https://github.com/user-attachments/assets/2f2aac55-c82c-4c8f-84ba-4e67148d5066)
![IMG_6420](https://github.com/user-attachments/assets/7e7755af-9ab6-4ffb-9172-d4267fcffca2)


This shortcut will:
1. Trigger when a message containing "Your requested authentication code:" is received.
2. Extract the 6-digit code from the message.
3. Send the code to the lambda-sqs endpoint.

### 3. Configure IBeam

Configure the IBeam Docker container to use the External Request Handler for 2FA:

1. Set `IBEAM_TWO_FA_HANDLER` to `EXTERNAL_REQUEST`.
2. Configure the following environment variables:

   ```
   IBEAM_EXTERNAL_REQUEST_METHOD=GET
   IBEAM_EXTERNAL_REQUEST_URL=https://your-api-gateway-url.execute-api.your-region.amazonaws.com/Prod/receive/
   IBEAM_EXTERNAL_REQUEST_TIMEOUT=300
   ```

   Replace `your-api-gateway-url` and `your-region` with the actual values from your lambda-sqs deployment.

## How It Works

1. When IBKR sends a 2FA code via SMS, the iPhone shortcut is triggered.
2. The shortcut extracts the code and sends it to the lambda-sqs `send` endpoint.
3. The code is stored in an SQS queue.
4. When IBeam requests the 2FA code, it calls the lambda-sqs `receive` endpoint.
5. The `receive` function retrieves the code from the SQS queue and returns it to IBeam.
6. IBeam uses the code to complete the 2FA process with IBKR.

## Troubleshooting

- Ensure all AWS resources are in the same region.
- Check CloudWatch logs for any errors in the Lambda functions.
- Verify that the iPhone shortcut is correctly configured and triggering.
- Ensure the IBeam container has network access to the lambda-sqs API endpoint.

## Security Considerations

- The 2FA codes are temporarily stored in an SQS queue. Ensure the queue is configured with appropriate security settings.
- Use HTTPS for all communications between IBeam and the lambda-sqs endpoints.
- Regularly rotate AWS access keys and review IAM permissions.

## Additional Resources

- [IBeam Documentation](https://github.com/Voyz/ibeam)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [Amazon SQS Documentation](https://docs.aws.amazon.com/sqs/)
```

This wiki page provides a comprehensive guide for users to set up and use the lambda-sqs project with IBeam for handling IBKR 2FA codes. It covers the setup process, explains how the system works, and includes sections on troubleshooting and security considerations. You can further customize this content based on your specific implementation details and any additional information you want to provide to your users.