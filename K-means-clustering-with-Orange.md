As the size of the data is a bit on the high side, and we do not want to chat like the R example and work on a sample, we will move the data to a PostgreSQL server to offload the processing.

After you have moved the data to the server ... Just kidding, I want you to be able to reproduce this, so here are the exact steps I used to upload the data to postgres:

First, create a table to hold our data

```
CREATE TABLE sms (
  square_id        int,
  time_interval    bigint,
  country_code     int,
  sms_in_activity  decimal,
  sms_out_activity decimal,
  call_in_activity decimal,
  call_out_activity decimal,
  internet_traffic_activity decimal
);
```

Now copy the data from the txt file you downloaded from https://dandelion.eu/datagems/SpazioDati/telecom-sms-call-internet-mi/resource/

```
COPY sms FROM '/Users/anze/Downloads/sms-call-internet-mi-2014-01-01.txt' WITH (format csv, delimiter E'\t');
```