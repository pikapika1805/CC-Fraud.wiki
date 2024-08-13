## The tasks objectives of these case study is to:
<br>(1) To develop API endpoints to stream the data
<br>(2) To integrate API to create a microservice web-based dashboard to stream the data
<br>(3) To develop roll-back mechanism 

## The study objectives:
To deliver a concept-level analysis of credit card fraud using a sample dataset, aiming to illustrate key patterns and insights in fraud detection. While the sample dataset may not provide comprehensive real-world insights, the analysis will enhance understanding of the underlying concepts and techniques used in credit card fraud detection.


## The APIs consumed by the dashboard
- Consolidated Transactions Fraud metrics - `curl "http://localhost:5000/stats_conso_card"`
- Consolidated statistical metrics - `curl "http://localhost:5000/conso_metrics"`
- Fraud by date - `curl "http://localhost:5000/fraud_by_date"`
- City Cardholder (fraud) - `curl "http://localhost:5000/cardholder_city_fraud"`
- Job Cardholder (fraud) - `curl "http://localhost:5000/job_cardholder_fraud"`
- Age cardholder (fraud) - `curl "http://localhost:5000/age_cardholder_fraud"`
- Geo Cardholder (fraud) - ` curl "http://localhost:5000/geo_cardholder_fraud"`
- User Logic - `curl -X POST http://localhost:5000/login \
     -H "Content-Type: application/json" \
     -d '{"username": "afikah_syafika", "password": "we$urvived"}'`