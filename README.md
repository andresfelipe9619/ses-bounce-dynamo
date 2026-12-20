# SES Bounce Dynamo

An AWS Lambda that keeps a record of every email Amazon SES could not deliver. SES reports bounces and complaints to an SNS topic; this function receives them and writes one row per message to a DynamoDB table, so you can see which addresses bounce, stop sending to them, and keep your sender reputation healthy.

## How it works

```
Amazon SES ──(bounce / complaint)──▶ SNS topic ──▶ Lambda (lambda.js) ──▶ DynamoDB: SESNotifications
```

For each SNS record, `lambda.js` reads the SES notification and stores:

| Type | Fields saved |
| --- | --- |
| Bounce | message id, SNS publish time, destination address, reporting mail server, type |
| Complaint | message id, SNS publish time, destination address, complaint feedback type and id, type |

Deliveries and other event types are ignored.

`parser.js` is a small helper for the other end: it reads a CSV export of the table (`results.csv`) and lists the notifications from the last month.

## Setting it up

1. Create a DynamoDB table named `SESNotifications` with `SESMessageId` (string) as the partition key.
2. Create an SNS topic and, in SES, send your identity's bounce and complaint notifications to it.
3. Create a Lambda (Node.js) from this folder with `lambda.js` as the handler file and `handler` as the export. Give its role `dynamodb:PutItem` on the table.
4. Subscribe the Lambda to the SNS topic.

To try the handler locally against your own AWS credentials, run `node test.js`: it feeds the sample event in `event.js` to the function. Use the SES mailbox simulator (`bounce@simulator.amazonses.com`) to produce real bounces safely.

## Stack

Node.js, AWS SDK for JavaScript v2, Amazon SES, SNS, Lambda and DynamoDB; Papa Parse and Luxon for the CSV helper.

## Author

Andrés Suárez, independent consultant and Forward Deployed Engineer in Cali, Colombia. I help teams make their AWS setup reliable and affordable: [andressuarez.dev](https://www.andressuarez.dev)
