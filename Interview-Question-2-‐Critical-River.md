Q-2 Write a python program which will update a table from S3 bucket to Dynamodb . It should be automated .

import boto3
import csv
from io import StringIO

def upload_table_to_dynamodb(s3_bucket_name, s3_object_key, dynamodb_table_name):
    # AWS credentials and region
    aws_access_key_id = 'your_access_key_id'
    aws_secret_access_key = 'your_secret_access_key'
    aws_region = 'your_aws_region'

    # S3 and DynamoDB clients
    s3_client = boto3.client('s3', aws_access_key_id=aws_access_key_id, aws_secret_access_key=aws_secret_access_key, region_name=aws_region)
    dynamodb_client = boto3.client('dynamodb', aws_access_key_id=aws_access_key_id, aws_secret_access_key=aws_secret_access_key, region_name=aws_region)

    # Read CSV data from S3
    response = s3_client.get_object(Bucket=s3_bucket_name, Key=s3_object_key)
    csv_data = response['Body'].read().decode('utf-8')

    # Parse CSV data
    csv_reader = csv.DictReader(StringIO(csv_data))

    # Upload data to DynamoDB
    for row in csv_reader:
        item = {key: value for key, value in row.items()}
        dynamodb_client.put_item(TableName=dynamodb_table_name, Item=item)

if __name__ == "__main__":
    # Specify your S3 bucket, S3 object key, and DynamoDB table name
    s3_bucket_name = 'your_s3_bucket_name'
    s3_object_key = 'your_s3_object_key.csv'
    dynamodb_table_name = 'your_dynamodb_table_name'

    # Call the function to upload the table
    upload_table_to_dynamodb(s3_bucket_name, s3_object_key, dynamodb_table_name)
+++++++++++++++++++++++

Note->
Make sure to replace placeholders like your_access_key_id, your_secret_access_key, your_aws_region, your_s3_bucket_name, your_s3_object_key.csv, and your_dynamodb_table_name with your actual AWS credentials, region, S3 details, and DynamoDB table name.

This code assumes that your CSV file in S3 has headers that match the attribute names in your DynamoDB table. Adjust the code as needed based on your specific use case and data structure.