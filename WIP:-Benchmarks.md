This page will contain benchmarks to get an idea of librarian performance against different use cases and data set sizes.

# Results

| Test Case                                   | 1MM Property Sales    | 4MM Consumer Complaints | 20MM Property Sales |
|---------------------------------------------|-----------------------| ------------------------| --------------------|
| Postgres, Parquet, Local Single File        | 4.9 seconds           | 32 seconds              | |
| Postgres, Parquet, 250k Record Batches      | 5.3 seconds           | 40 seconds              | |



# Methodology 

Each test was executed using the following machine and go versions. The reported time is the average of 10 test executions.

## Machine
```
Hardware:

    Hardware Overview:

      Model Name: MacBook Pro
      Model Identifier: MacBookPro18,3
      Model Number: Z15G001X2LL/A
      Chip: Apple M1 Pro
      Total Number of Cores: 10 (8 performance and 2 efficiency)
      Memory: 32 GB
      System Firmware Version: 10151.41.12
      OS Loader Version: 10151.41.12
```

## Go Configuration

```
go version
go version go1.21.3 darwin/arm64
```

# Datasets

| Dataset Name         | Description | Data Link   | Schema Link              | Configuration Link | Input # of Rows | Parquet Size Bytes |
|----------------------|-------------|-------------|--------------------------| -------------------|-----------------|--------------------|
| 1MM Property Sales       | desc| data link| schema link | config length | 1097629 | 48MB |
| 4MM Consumer Complaints  | desc| data link| schema link | config length | 4345833 | 2GB |



## 1MM Property Sales

https://data.ct.gov/api/views/5mzw-sjtu/rows.csv?accessType=DOWNLOAD


## 4MM Consumer Complaints

https://www.consumerfinance.gov/data-research/consumer-complaints/#download-the-data

```
cp ~/Downloads/complaints.csv dev/data/local


COPY consumer_complaints(
    date_received,
    product,
    sub_product,
    issue,
    sub_issue,
    consumer_complaint_narrative,
    company_public_response,
    company,
    state,
    zip_code,
    tags,
    consumer_consent_provided,
    submitted_via,
    date_sent_to_company,
    company_response_to_consumer,
    timely_response,
    consumer_disputed,
    complaint_id
)
FROM '/tmp/data/local/complaints.csv'
WITH (
    FORMAT csv,
    HEADER true,
    QUOTE '"',
    DELIMITER ',',
    NULL ''
```




