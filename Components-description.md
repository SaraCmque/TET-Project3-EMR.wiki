# 1. Ingest Layer Explanation

# 2. Processing Layer Explanation

# 3. Data Visualization Layer Explanation

The Data Visualization Layer of our project provides access to analytical results generated from combined datasets (API data and relational database) using Spark (SparkSQL and SparkML). These results are stored in Amazon S3 (Refined Zone) in Parquet format and can be queried using Amazon Athena and API Gateway.

## 🛠 Components Used:
- Amazon Athena: Executes SQL queries directly on data stored in S3.
- AWS Lambda: Serves as an API handler to trigger Athena queries.
- Amazon API Gateway: Provides REST endpoints to access Lambda.
- Amazon S3: Stores the refined datasets used by Athena.

## 🚀 How It Works
1. Data Preparation (outside the scope of this layer):
   - Spark jobs perform descriptive and advanced analytics using DataFrame pipelines.
   - Results are exported in Parquet format to s3://eafit-project-3-bucket/refined/....
2. Table Registration in Athena:
   - External tables are created in Athena pointing to those S3 paths.
   - Example table: _estadisticas_congestion_ from [visualization/athena/tables/congestion_statistics](visualization/athena/tables/congestion_statistics.json).
3. Lambda Function (project3-api-handler):
   - Receives HTTP requests triggered by **API Gateway.**
   - Based on the route (/congestion-stats, /correlations, etc.), it:
      - Maps the path to a specific Athena SQL query.
      - Executes the query via boto3.athena.start_query_execution.
      - Waits for completion.
      - Retrieves and formats the results as JSON.
4. API Gateway Integration:
   - Configured as a trigger for the Lambda function.
   - Each path corresponds to an endpoint (e.g., GET /correlations).
   - Response from Lambda is returned to the client.

## ⚙️ How to Run It

### Testing an Endpoint (Example: /congestion-stats)

1. Deploy Lambda using AWS Console or CLI with the handler code.
2. Configure API Gateway:
   - Connect to the Lambda function.
   - Add routes like /congestion-stats, /correlations, etc.
3. Send a Request (e.g., using curl or Postman):
   ```bash
   curl https://<api-id>.execute-api.<region>.amazonaws.com/production/congestion-stats
   ```
4. Expected JSON response:
   ```bash
   {"data": [{"congestion_level_num": "1", "days_count": "20", "avg_incidents": "6.3", "avg_temp": "25.73", "avg_precip": "2.32"}, {"congestion_level_num": "2", "days_count": "137", "avg_incidents": "12.357664233576642", "avg_temp": "25.13576642335768", "avg_precip": "5.966423357664232"}, {"congestion_level_num": "3", "days_count": "208", "avg_incidents": "17.47596153846154", "avg_temp": "25.117307692307705", "avg_precip": "7.20528846153846"}], "query_execution_id": "b200c4e5-9ef0-46b0-ac9b-36ea541c0639"}
   ```