## Data Visualization Dataset API Unit Test
<br> Base URL: `http://localhost:5000`
| Charts | API used | Unit Test Function | Unit Test Description |                                                                                                      
|-----|----|----|----|
|<img width="1440" alt="image" src="https://github.com/user-attachments/assets/e0cb62d2-bd7d-4785-a436-42a094c46f2f">|`/stats_conso_card`| `test_get_stats_conso_card`| Test expected values from API entries |
|<img width="716" alt="image" src="https://github.com/user-attachments/assets/a5928b66-f8ca-4401-9f9c-22ae66969880">|`/fraud_by_date`| `test_get_fraud_by_date`| Test expected values from API entries |
|<img width="718" alt="image" src="https://github.com/user-attachments/assets/0a161a55-8d95-45d1-9368-0b818f991565">|`/conso_metrics`| `test_get_conso_metrics`| Test expected values from API entries |
|<img width="718" alt="image" src="https://github.com/user-attachments/assets/33e95b75-1634-45d6-9cec-0a1789e8a0e2">|`/job_cardholder_fraud`| `test_get_cardholder_job_fraud`| Test expected values from API entries |
|<img width="712" alt="image" src="https://github.com/user-attachments/assets/fa63454a-d148-40cb-913f-5fed49397441">|`/cardholder_city_fraud`| `test_get_cardholder_city_fraud`| Test expected values from API entries |
|<img width="716" alt="image" src="https://github.com/user-attachments/assets/0df15d87-19ed-472e-9e45-102f9a8511a4"> |`/geo_cardholder_fraud`| `test_get_fraud_by_date`| Test expected values from API entries |
|<img width="718" alt="image" src="https://github.com/user-attachments/assets/b5c8b4a6-4cfc-4d32-b438-0ac7a6817f86">|`/age_cardholder_fraud`| `get_cardholder_city_both`| Test expected values from API entries |

| Other Elements | API used | Unit Test Function | Unit Test Description |                                                                                                      
|-----|----|----|----|
|<img width="435" alt="image" src="https://github.com/user-attachments/assets/4ee7b481-6b40-4644-b22b-62719296cf28">|`/login \ -H "Content-Type: application/json" \ -d '{"username": "afikah_syafika", "password": "we$urvived"}'`| `test_login_success`, `test_login_missing_username`, `test_login_missing_password`, `test_login_invalid_credentials`| Test logic credentials, missing username and password and invalid credentials |
| Source Dataset Orchestration |`data'`|`test_get_data`| Test whether the dataset can be returned through the api|