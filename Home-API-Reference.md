Welcome to the class-schedule_ASP-Server wiki!

This is where we'll write down the API reference to explain the possible endpoints for the [Production Server](hilcoe-class-schedule.herokuapp.com/api/Schedule) deployment.

## Routes

### List Schedules (`/api/Schedule`) route
This route returns the a the List of Class Schedules that were generated from the file gotten from HiLCoE
https://hilcoe-class-schedule.herokuapp.com/api/Schedule
```
[
  "1802C & 1801",
  "1802A",
  "1802B",
  "1801",
  "1802C",
  "DRB1901",
  "DRB1902A",
  "DRB1902B",
  "DRB2002",
  "Merge1",
  "2001A",
  "2001B",
  "Merge2",
  "Merge3",
  "Merge4",
  "DRB2101",
  "DRB2102A",
  "DRB2102B",
  "DRBSE2102A",
  "DRBSE2102B",
  "DRB2103",
  "DRBSE2103",
  "DataMngBC",
  "DataMngAC",
  "DRBSE2101"
]
```

### Get a specific schedule (`/api/Schedule/{batch}`) route
This route returns the schedule data for a specific batch
https://hilcoe-class-schedule.herokuapp.com/api/Schedule/1802A
```
{
  "_ID": "621a5947042418a991879ad6",
  "batchId": "1802A",
  "shift": "Regular",
  "program": "Degree",
  "days": [
    {
      "doW": "Mon",
      "periods": [
        {
          "number": 1,
          "name": "Unix Systems Administration",
          "code": "CS362",
          "room": "LR 302",
          "time": "08:20 - 10:00",
          "lecturer": "Ashenafi Kassahun"
        },
        {
          "number": 2,
          "name": "Data Mining",
          "code": "CS447",
          "room": "LR 401",
          "time": "10:30 - 12:10",
          "lecturer": "Dr Eyob Negussie"
        },
        {
          "number": 3,
          "name": "Unix Systems Administration LAB",
          "code": "CS362 LAB",
          "room": "Lab 301",
          "time": "13:30 - 15:10",
          "lecturer": "Tilahun Yeshambel"
        },
        {
          "number": 4,
          "name": null,
          "code": null,
          "room": null,
          "time": "15:30 - 17:10",
          "lecturer": null
        }
      ]
    },
    {
      "doW": "Tue",
      "periods": [
        {
          "number": 1,
          "name": null,
          "code": null,
          "room": null,
          "time": "08:20 - 10:00",
          "lecturer": null
        },
        {
          "number": 2,
          "name": null,
          "code": null,
          "room": null,
          "time": "10:30 - 12:10",
          "lecturer": null
        },
        {
          "number": 3,
          "name": null,
          "code": null,
          "room": null,
          "time": "13:30 - 15:10",
          "lecturer": null
        },
        {
          "number": 4,
          "name": null,
          "code": null,
          "room": null,
          "time": "15:30 - 17:10",
          "lecturer": null
        }
      ]
    },
    {
      "doW": "Wed",
      "periods": [
        {
          "number": 1,
          "name": null,
          "code": null,
          "room": null,
          "time": "08:20 - 10:00",
          "lecturer": null
        },
        {
          "number": 2,
          "name": null,
          "code": null,
          "room": null,
          "time": "10:30 - 12:10",
          "lecturer": null
        },
        {
          "number": 3,
          "name": null,
          "code": null,
          "room": null,
          "time": "13:30 - 15:10",
          "lecturer": null
        },
        {
          "number": 4,
          "name": null,
          "code": null,
          "room": null,
          "time": "15:30 - 17:10",
          "lecturer": null
        }
      ]
    },
    {
      "doW": "Thu",
      "periods": [
        {
          "number": 1,
          "name": null,
          "code": null,
          "room": null,
          "time": "08:20 - 10:00",
          "lecturer": null
        },
        {
          "number": 2,
          "name": "Unix Systems Administration",
          "code": "CS362",
          "room": "LR 201",
          "time": "10:30 - 12:10",
          "lecturer": "Ashenafi Kassahun"
        },
        {
          "number": 3,
          "name": "Data Mining",
          "code": "CS447",
          "room": "LR 202",
          "time": "13:30 - 15:10",
          "lecturer": "Dr Eyob Negussie"
        },
        {
          "number": 4,
          "name": "Unix Systems Administration LAB",
          "code": "CS362 LAB",
          "room": "Lab 301",
          "time": "15:30 - 17:10",
          "lecturer": "Tilahun Yeshambel"
        }
      ]
    },
    {
      "doW": "Fri",
      "periods": [
        {
          "number": 1,
          "name": null,
          "code": null,
          "room": null,
          "time": "08:20 - 10:00",
          "lecturer": null
        },
        {
          "number": 2,
          "name": null,
          "code": null,
          "room": null,
          "time": "10:30 - 12:10",
          "lecturer": null
        },
        {
          "number": 3,
          "name": "Software Testing",
          "code": "CS448",
          "room": "LR 302",
          "time": "13:30 - 15:10",
          "lecturer": "Dr. Dagmawi Lemma"
        },
        {
          "number": 4,
          "name": "IT Project MAnagement",
          "code": "CS495",
          "room": "LR 401",
          "time": "15:30 - 17:10",
          "lecturer": "Abebe Girmay"
        }
      ]
    },
    {
      "doW": "Sat",
      "periods": [
        {
          "number": 1,
          "name": null,
          "code": null,
          "room": null,
          "time": "08:20 - 10:00",
          "lecturer": null
        },
        {
          "number": 2,
          "name": null,
          "code": null,
          "room": null,
          "time": "10:30 - 12:10",
          "lecturer": null
        },
        {
          "number": 3,
          "name": null,
          "code": null,
          "room": null,
          "time": "13:30 - 15:10",
          "lecturer": null
        },
        {
          "number": 4,
          "name": null,
          "code": null,
          "room": null,
          "time": "15:30 - 17:10",
          "lecturer": null
        }
      ]
    }
  ]
}
```

### Get all Schedules (`api/Schedule/all`) route
This route returns every single schedule as one giant array of objects.
https://hilcoe-class-schedule.herokuapp.com/api/Schedule/all
```
[
{"_ID":"621a5947042418a991879ad6","batchId":"1802A","shift":"Regular","program":"Degree","days":[{"doW":"Mon","periods":[{"number":1,"name":"Unix Systems Administration","code":"CS362","room":"LR 302","time":"08:20 - 10:00","lecturer":"Ashenafi Kassahun"},{"number":2,"name":"Data Mining","code":"CS447","room":"LR 401","time":"10:30 - 12:10","lecturer":"Dr Eyob Negussie"},{"number":3,"name":"Unix Systems Administration LAB","code":"CS362 LAB","room":"Lab 301","time":"13:30 - 15:10","lecturer":"Tilahun Yeshambel"},{"number":4,"name":null,"code":null,"room":null,"time":"15:30 - 17:10","lecturer":null}]},{"doW":"Tue","periods":[{"number":1,"name":null,"code":null,"room":null,"time":"08:20 - 10:00","lecturer":null},{"number":2,"name":null,"code":null,"room":null,"time":"10:30 - 12:10","lecturer":null},{"number":3,"name":null,"code":null,"room":null,"time":"13:30 - 15:10","lecturer":null},{"number":4,"name":null,"code":null,"room":null,"time":"15:30 - 17:10","lecturer":null}]},{"doW":"Wed","periods":[{"number":1,"name":null,"code":null,"room":null,"time":"08:20 - 10:00","lecturer":null},{"number":2,"name":null,"code":null,"room":null,"time":"10:30 - 12:10","lecturer":null},{"number":3,"name":null,"code":null,"room":null,"time":"13:30 - 15:10","lecturer":null},{"number":4,"name":null,"code":null,"room":null,"time":"15:30 - 17:10","lecturer":null}]},{"doW":"Thu","periods":[{"number":1,"name":null,"code":null,"room":null,"time":"08:20 - 10:00","lecturer":null},{"number":2,"name":"Unix Systems Administration","code":"CS362","room":"LR 201","time":"10:30 - 12:10","lecturer":"Ashenafi Kassahun"},{"number":3,"name":"Data Mining","code":"CS447","room":"LR 202","time":"13:30 - 15:10","lecturer":"Dr Eyob Negussie"},{"number":4,"name":"Unix Systems Administration LAB","code":"CS362 LAB","room":"Lab 301","time":"15:30 - 17:10","lecturer":"Tilahun Yeshambel"}]},{"doW":"Fri","periods":[{"number":1,"name":null,"code":null,"room":null,"time":"08:20 - 10:00","lecturer":null},{"number":2,"name":null,"code":null,"room":null,"time":"10:30 - 12:10","lecturer":null},{"number":3,"name":"Software Testing","code":"CS448","room":"LR 302","time":"13:30 - 15:10","lecturer":"Dr. Dagmawi Lemma"},{"number":4,"name":"IT Project MAnagement","code":"CS495","room":"LR 401","time":"15:30 - 17:10","lecturer":"Abebe Girmay"}]},{"doW":"Sat","periods":[{"number":1,"name":null,"code":null,"room":null,"time":"08:20 - 10:00","lecturer":null},{"number":2,"name":null,"code":null,"room":null,"time":"10:30 - 12:10","lecturer":null},{"number":3,"name":null,"code":null,"room":null,"time":"13:30 - 15:10","lecturer":null},{"number":4,"name":null,"code":null,"room":null,"time":"15:30 - 17:10","lecturer":null}]}]},
...
]
```