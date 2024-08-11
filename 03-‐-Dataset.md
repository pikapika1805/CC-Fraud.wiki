## Dataset Schema

|Data Fields   | Spark Data type  | Pandas Data Type  | Description |
|------------|------------|------------|------------|
| trans_date_trans_time | timestamp | datetime64[ns]  | Transaction DateTime  |
| merchant | string |object| Merchant Name |
| category | string |object| Category of Merchant |
| amt | decimal(10,2) |  float64  | Amount of Transaction |
| city | string |  object         | City of Credit Card Holder |
| state | string | object          | State of Credit Card Holder |
| lat | double |  float64 | Latitude Location of Purchase |
| long | double | float64  | Longitude Location of Purchase |
| city_pop | integer   |  int32  |  Credit Card Holder's City Population|
| job | string |object| Job of Credit Card Holder |
| dob | date |object| Date of Birth of Credit Card Holder |
| trans_num | string |  object | Transaction Number|
| merch_lat | double |  float64 |  Latitude Location of Merchant |
| merch_long | double |  float64 | Longitude Location of Merchant |
| is_fraud | string | object  |  Whether Transaction is Fraud or Not |


## Dataset Raw
- https://www.kaggle.com/datasets/neharoychoudhury/credit-card-fraud-data/data

## Dataset Transformed
- https://github.com/pikapika1805/CC-Fraud/blob/main/api_dataset/cc_transactions_detail.parquet








